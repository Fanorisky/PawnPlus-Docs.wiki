# Expressions

Bayangkan kamu ingin menulis fungsi `Filter(list, kondisi)` di mana **kondisi**-nya bisa kamu tentukan dari luar saat runtime, bukan di-hardcode. Di Pawn biasa ini sulit, karena kamu tidak bisa "menyimpan sebuah operasi" dalam variabel lalu mengeksekusinya nanti.

**Expression** PawnPlus menyelesaikan ini. Anggap expression itu seperti **resep yang ditulis di kertas**: resepnya belum dimasak, cuma instruksi. Kamu bisa menyimpan, menggabung, dan menyerahkan resep itu ke orang lain, lalu "memasak"-nya (mengeksekusi) kapan pun kamu mau.

Secara teknis, expression adalah struktur pohon (tree) rekursif yang terdiri dari operasi dan operand. Mirip [iterator](Iterators), perilakunya tergantung cara dia dibuat. Expression bersifat **immutable** (tidak bisa diubah setelah dibuat) dan saling terhubung **by reference**.

```
  expr_add(expr_const(10), expr_const(5))

           [ + ]            <- root: operasi penjumlahan
          /     \
      [ 10 ]   [ 5 ]        <- operand (juga expression)

  expr_get(...) -> "memasak resep" -> 15
```

* [Membuat dan mengeksekusi](#membuat-dan-mengeksekusi)
* [Immutability dan referensi](#immutability-dan-referensi)
* [Parameter (expr_arg & expr_bind)](#parameter)
* [Eksekusi dan pesan](#eksekusi-dan-pesan)
* [Parser: menulis expression dari string](#parser)
* [Lifetime dan garbage collection](#lifetime-dan-garbage-collection)
* [Daftar native penting](#daftar-native-penting)

## Membuat dan mengeksekusi

Expression dibangun dari nilai awal atau dari expression lain:

```pawn
new Expression:arg1 = expr_const(10);       // nilai konstan 10
new Expression:arg2 = expr_const(5);        // nilai konstan 5
new Expression:add  = expr_add(arg1, arg2); // expression yang menjumlahkan keduanya
print_s(str_val(expr_get_var(add)));        // eksekusi & cetak hasilnya -> 15
```

Ada banyak jenis expression: nullary (tanpa operand), unary (satu operand), binary (dua), ternary (tiga), dan variadic.

## Immutability dan referensi

Karena expression tidak bisa diubah setelah dibuat, menggabungkannya **tidak menduplikasi** instance. Baik `expr_delete` maupun garbage collection tidak bisa benar-benar menghapus expression selama masih dipakai expression lain:

```pawn
new Expression:arg  = expr_const(10);
new Expression:expr = expr_neg(arg);   // expression negasi, memakai arg
expr_delete(arg);                       // tidak benar-benar terhapus karena dipakai expr
assert !expr_valid(arg);                // tapi REFERENSI arg sudah tidak valid
assert expr_get(expr) == -10;           // expr tetap berfungsi
```

## Parameter

Inilah kekuatan utama expression: merepresentasikan operasi abstrak yang **parameternya diisi belakangan**. `expr_arg(0)` adalah placeholder untuk argumen eksternal:

```pawn
stock DoSomething(List:l, Expression:e)
{
    for_list(it : l)
    {
        new Variant:v = iter_get_var(it);
        v = expr_get_var(expr_bind(e, expr_const_var(v)));   // isi $arg0 dengan v
        iter_set_var(it, v);
    }
}
```

Panggil `DoSomething(l, expr_neg(expr_arg(0)))` untuk menegasikan semua nilai di list, apa pun tipenya. `expr_bind` mengikat (binding) expression ke nilai konstan. Tanpa binding, nilai `expr_arg(0)` tidak terselesaikan.

> `expr_bind` hanya mengisi sublist argumen awal. Sisanya digeser agar bisa diisi panggilan `expr_bind` berikutnya. Misalnya `expr_bind(expr_add(expr_arg(0), expr_arg(1)), expr_const(10))` mengikat `$arg0` ke 10, sedangkan `$arg1` tetap kosong untuk binding berikutnya.

## Eksekusi dan pesan

Saat expression dieksekusi, dia melakukan operasinya menggunakan operand yang diberikan. Operand menerima "pesan" sesuai jenis expression yang dieksekusi. Misalnya call expression mengirim pesan "evaluate" ke tiap argumen, lalu pesan "call" ke fungsinya.

Artinya expression tidak selalu berperilaku sama di semua konteks. Contohnya comma expression: saat dipakai sebagai argumen fungsi dia mengembalikan semua nilai; saat dipakai sebagai operand tunggal sebuah operator (`+` dll) hanya nilai terakhir; di dalam `expr_void` tidak menghasilkan nilai sama sekali.

## Parser

Untuk menulis expression kompleks dengan sintaks yang lebih mudah dibaca, pakai `expr_parse` untuk mengubah string menjadi expression tree:

```pawn
new Expression:e = expr_parse("$arg0 + $arg1 * 2");
new result = expr_get(expr_bind(e, expr_const(5), expr_const(3)));  // 5 + 3*2 = 11
```

Sintaksnya mirip Pawn tapi ada beberapa perbedaan penting:

* Hanya **expression** yang didukung, tidak ada statement.
* `,` dan `;` setara secara semantik.
* `$arg0`, `$arg1`, ... merepresentasikan `expr_arg(0)`, `expr_arg(1)`, ...
* `$env` merepresentasikan `expr_env()` (environment global).
* String dan karakter di-tag dengan `char:`.
* Operasi mengikuti semantik operasi **variant**, bukan aturan Pawn standar.
* `try[main]catch[fallback]` -> `expr_try`. `void(expr)` -> `expr_void`.
* Operator unary `*`, `&`, `@` -> `expr_extract`, `expr_variant`, `expr_string`.

Ada juga beberapa intrinsic function bawaan di parser:

| Nama | Arti | Contoh |
|------|------|--------|
| `null` / `true` / `false` | nilai literal | |
| `cellmin` / `cellmax` / `cellbits` | konstanta cell | |
| `concat` | gabung semua argumen jadi string | `concat("a", "b", "c")` |
| `eval` | parse argumen pertama lalu eksekusi pada sisanya | `eval("$arg0 + $arg1", 5, 6)` |
| `unpack` | kembalikan semua elemen array berurutan | `unpack({1, 2, 3})` |
| `cast` | ubah tag semua argumen | `cast(tagof(Float:), 1, 2, 3)` |

> **Keamanan parser:** parser bisa dikonfigurasi untuk membatasi sintaks yang diizinkan. Ini penting kalau string expression berasal dari input pemain. Misalnya `parser_bare` melarang semua sintaks tambahan, `parser_allow_natives` mengizinkan akses native, dll. Gunakan flag yang seketat mungkin untuk input yang tidak tepercaya.

## Lifetime dan garbage collection

Expression di-garbage-collect seperti string, variant, dan iterator, karena kebanyakan dipakai sebagai argumen sementara. Kalau sebuah expression perlu bertahan lama, pakai `expr_acquire` dan `expr_release`:

```pawn
new Expression:e = expr_acquire(expr_parse("$arg0 * 2"));
// ... simpan & pakai lama ...
expr_release(e);
```

Expression yang masih dipakai expression lain akan dikeluarkan dari pool aktif saat "dihapus", tapi objek sebenarnya bertahan sampai tidak ada lagi yang memakainya. Detail di halaman [Garbage collection dan resource management](Garbage-collection-and-resource-management).

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Konstanta/arg | `expr_const`, `expr_const_var`, `expr_arg`, `expr_arg_pack`, `expr_env` |
| Aritmatika | `expr_add`, `expr_sub`, `expr_mul`, `expr_div`, `expr_mod`, `expr_neg` |
| Logika/banding | `expr_eq`, `expr_neq`, `expr_lt`, `expr_gt`, `expr_and`, `expr_or`, `expr_not` |
| Kontrol | `expr_cond`, `expr_try`, `expr_void`, `expr_comma`, `expr_select`, `expr_where` |
| Binding/eksekusi | `expr_bind`, `expr_call`, `expr_get`, `expr_get_var`, `expr_set` |
| Parser | `expr_parse` |
| Lifetime | `expr_acquire`, `expr_release`, `expr_delete`, `expr_valid` |

---

Topik terkait: [Iterators](Iterators), [Variants](Variants), [Lists](Lists), [String formatting](String-formatting).
