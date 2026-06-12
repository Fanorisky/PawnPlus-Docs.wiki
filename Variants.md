# Variants

Bayangkan kamu punya sebuah kotak ajaib. Kotak ini bisa kamu isi apa saja: angka, angka desimal, teks, bahkan referensi ke kotak lain. Dan yang keren, kotak ini **ingat** jenis isinya. Saat kamu buka lagi, dia bisa bilang "oh, tadi yang kamu masukkan itu `Float`, lho".

Nah, kotak ajaib itulah yang disebut **Variant** di PawnPlus.

```
  Pawn biasa (cell)          Variant
  +-----------+         +-----------+-----------+
  |  1078523331  |  -->  |   value   |    tag    |
  +-----------+         |   3.14    |  Float:   |
   "cuma angka mentah"   +-----------+-----------+
                          "value + tag tersimpan"
```

Di Pawn biasa, semua nilai pada dasarnya cuma sebuah `cell` (angka 32-bit). Kalau kamu simpan `1.5` ke variabel tanpa tag, Pawn nggak tahu lagi kalau itu sebenarnya float, dia cuma lihat angka mentahnya. Tag (`Float:`, `bool:`, dsb.) cuma "hint" saat compile, dan hilang saat runtime. Variant memperbaiki ini: dia menyimpan **nilai + tag-nya sekaligus** secara runtime.

* [Kenapa butuh variant?](#kenapa-butuh-variant)
* [Membuat variant](#membuat-variant)
* [Mengambil nilai (aman vs tidak aman)](#mengambil-nilai)
* [Variant array](#variant-array)
* [Operasi dan operator](#operasi-dan-operator)
* [Variant multidimensi](#variant-multidimensi)
* [Jenis-jenis variant](#jenis-jenis-variant)
* [Lifetime dan garbage collection](#lifetime-dan-garbage-collection)
* [Daftar native penting](#daftar-native-penting)

## Kenapa butuh variant?

Variant adalah **fondasi** dari semua dynamic container di PawnPlus. List, Map, Pool, Linked list, semuanya secara internal menyimpan nilai sebagai variant. Itulah kenapa kontainer-kontainer ini bisa menyimpan tipe data campuran (heterogen) dalam satu wadah.

Contoh kasus nyata: kamu mau bikin sistem "atribut item" di server RP. Satu item bisa punya atribut `durability` (integer), `weight` (float), `name` (string). Tanpa variant, kamu harus bikin tiga array terpisah. Dengan variant (lewat Map misalnya), kamu bisa simpan semuanya dalam satu wadah, dengan tipe asli tiap nilai tetap terjaga.

## Membuat variant

Variant dibuat dari sebuah nilai. Tag dari nilai itu otomatis ikut tersimpan:

```pawn
new Variant:v = var_new(3.14);
assert var_tagof(v) == tagof(Float:);
```

`var_tagof` dan `var_sizeof` ini setara dengan operator `tagof` dan `sizeof` di Pawn, bedanya jalan di runtime berdasarkan info yang tersimpan di dalam variant.

Cara membuat variant tergantung jenis nilainya:

```pawn
new Variant:a = var_new(42);              // dari satu cell
new Variant:b = var_new(true);            // bool ikut tersimpan tagnya
new Variant:c = var_new(5.5);             // float
new Variant:d = var_new_str("halo");      // dari string
new Variant:e = var_new_arr({1, 2, 3});   // dari array
new Variant:f = var_new_var(a);           // menyalin variant lain
new Variant:g = VAR_NULL;                 // variant kosong (null)
```

## Mengambil nilai

Ada dua cara mengambil nilai dari variant: **tidak aman** dan **aman**. Pilih yang aman kalau kamu tidak 100% yakin tipe isinya.

Cara tidak aman (`var_get`), kamu harus tahu sendiri tag-nya dan me-retag manual:

```pawn
new Variant:v = var_new(3.14);
new Float:f = Float:var_get(v);   // kamu "berasumsi" isinya float
```

Kalau ternyata isinya bukan float, kamu dapat angka sampah dan bug yang susah dilacak. Makanya, cara **aman** (`var_get_safe`) lebih disarankan:

```pawn
new Variant:v1 = var_new(true);
new Variant:v2 = var_new(-1.0);
new c, bool:b, Float:f;

assert var_get_safe(v1, c) && c == 1;     // bool boleh masuk ke untagged
assert var_get_safe(v1, b) && b == true;  // bool ke bool, cocok
assert var_get_safe(v2, f) && f == -1.0;  // float ke float, cocok
assert !var_get_safe(v2, c);              // float ke int? GAGAL, return false
```

`var_get_safe` membandingkan tag variant dengan tag variabel tujuan, dan baru mengisi nilainya kalau dianggap kompatibel. Ada dua aturan kompatibilitas:

* Nilai dengan **tag lemah** (tag yang tidak diawali huruf kapital) boleh masuk ke variabel tanpa tag.
* `String` dan `Variant` boleh disimpan ke `ConstString` dan `ConstVariant`.

## Variant array

Variant tidak cuma bisa menyimpan satu cell, tapi juga array satu dimensi:

```pawn
new Variant:v = var_new_arr(Float:{1.1, 2.2, 3.3});
assert var_tagof(v) == tagof(Float:);
assert var_sizeof(v) == 3;
assert Float:var_get(v, 0) == 1.1;   // offset 0
assert Float:var_get(v, 1) == 2.2;   // offset 1
assert Float:var_get(v, 2) == 3.3;   // offset 2
```

`var_new_arr` otomatis menentukan ukuran dan tag array lalu menyalin datanya ke dalam variant.

Variant non-array bersifat **immutable** (tidak bisa diubah) supaya tidak ada efek samping tak sengaja saat di-passing antar fungsi. Tapi isi variant array boleh diubah (selama tag dan strukturnya tetap):

```pawn
new Variant:v = var_new_arr({1, 2, 3});
var_set_cell(v, 1, 55);              // ubah elemen index 1 jadi 55
// atau pakai versi aman:
var_set_cell_safe(v, 1, 55);
```

## Operasi dan operator

Variant mendukung operator standar, seolah-olah operasi itu diterapkan pada nilai di dalamnya:

```pawn
new Variant:v = var_new(12);
v = var_mul(v, var_new(16));
assert var_eq(v, var_new(192));
```

Native operatornya: `var_add`, `var_sub`, `var_mul`, `var_div`, `var_mod`, `var_neg`, `var_inc`, `var_dec`. Untuk perbandingan: `var_eq`, `var_neq`, `var_lt`, `var_gt`, `var_lte`, `var_gte`, `var_not`.

> **Catatan:** di versi sekarang, kedua variant harus bertipe kompatibel agar operator berhasil. Kamu tidak bisa langsung mengalikan variant float dengan variant integer.

Operator juga bekerja pada array variant, asal tag dan ukurannya cocok. Elemen di kedua array dipasangkan dan operasi dilakukan per pasangan:

```pawn
new String:arr[3];
arr[0] = @("a"), arr[1] = @("b"), arr[2] = @("c");
new Variant:v = var_new_arr(arr);
v = var_add(v, var_new(@("x")));
assert str_val(v) == @("({ax, bx, cx})");  // "x" ditempel ke semua string
```

Kalau variant menyimpan referensi ke string atau variant lain, nilainya akan ikut diperiksa saat dibandingkan. Kalau kamu hanya ingin membandingkan **referensinya saja** (bukan isi), tag nilainya dengan `Ref<String>` atau `Ref<Variant>`:

```pawn
new Variant:a = var_new(@("str"));
new Variant:b = var_new(@("str"));
assert var_eq(a, b);   // isinya sama -> equal

new Variant:c = var_new(Ref<String>:@("str"));
new Variant:d = var_new(Ref<String>:@("str"));
assert var_neq(c, d);  // referensinya beda -> not equal
```

## Variant multidimensi

Selain array 1D, variant juga bisa dibangun dari array 2D dan 3D:

```pawn
new arr1[2][2];
new arr2[3][3][3];
new Variant:v1 = var_new_arr_2d(arr1);
new Variant:v2 = var_new_arr_3d(arr2);
```

Untuk mengakses array multidimensi di dalam variant, ada keluarga fungsi `_md` yang menerima **array offset** bukan offset tunggal:

```pawn
new arr[2][2];
new Variant:v = var_new_arr_2d(arr);
var_set_cell_md(v, {1, 0}, 1);    // set [1][0] = 1
var_set_cell_md(v, {1, 1}, 2);    // set [1][1] = 2
new arr2[2];
var_get_md_arr(v, {1}, arr2);     // ambil baris [1]
assert arr2[0] == 1 && arr2[1] == 2;
```

Fungsi `_md` juga bisa dipakai untuk mengekstrak sub-array dari array biasa:

```pawn
new Variant:v = var_new_arr("abc_def");
new arr[4];
var_get_md_arr(v, {4}, arr);      // mulai dari offset 4
assert !strcmp(arr, "def");
```

## Jenis-jenis variant

Sebuah variant bisa dibangun dari empat jenis nilai: **single cell** (tag apa pun), **array** (tag apa pun, dimensi apa pun), **string** (array tanpa tag), atau **variant lain**.

```
   single cell      array            string         null
  +---------+   +---+---+---+   +---+---+---+---+   +-------+
  |   42    |   | 1 | 2 | 3 |   | h | a | l | o |   | (none)|
  +---------+   +---+---+---+   +---+---+---+---+   +-------+
   sizeof 1       sizeof 3        tag 'char'        VAR_NULL
```

Ada perbedaan penting antara variant dari array dan variant dari string. Secara internal, string variant punya tag khusus `char` yang membuatnya tidak kompatibel dengan array biasa:

```pawn
assert var_new_str("test") != var_new_arr("test");
assert var_new_str("test") == var_new_arr(char@:"test");
assert str_val(var_new(char@:'A')) == @("(A)");
```

Ada juga **null variant**, diwakili oleh `VAR_NULL`. Ukurannya nol dan tidak bisa dihapus. Berguna untuk merepresentasikan nilai "kosong" di dalam kontainer (misalnya slot kosong di pool atau list).

Konstanta penting:

```pawn
const Variant:VAR_NULL = Variant:0;        // variant kosong
const Variant:INVALID_VARIANT = Variant:-1; // penanda variant tidak valid
```

## Lifetime dan garbage collection

Variant di-garbage-collect sama seperti dynamic string dan iterator. Variant yang baru dibuat hanya hidup **sementara** (otomatis dibersihkan), kecuali kamu "kunci" dengan `var_acquire`. Setelah selesai dipakai, lepaskan dengan `var_release`:

```pawn
new Variant:v = var_acquire(var_new(100));  // kunci, akan bertahan
// ... pakai v berkali-kali ...
var_release(v);                              // lepaskan
```

Untuk validasi dan penghapusan eksplisit:

```pawn
new Variant:v = var_new(5);
assert var_valid(v);
var_delete(v);
```

Detail lengkap soal manajemen lifetime ada di halaman [Garbage collection dan resource management](Garbage-collection-and-resource-management).

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat | `var_new`, `var_new_arr`, `var_new_arr_2d`, `var_new_arr_3d`, `var_new_str`, `var_new_var`, `var_new_buf`, `var_clone` |
| Ambil nilai | `var_get`, `var_get_arr`, `var_get_str`, `var_get_safe`, `var_get_arr_safe` |
| Ambil multidim | `var_get_md`, `var_get_md_arr`, `var_get_md_safe` |
| Set nilai | `var_set_cell`, `var_set_cell_safe`, `var_set_cells`, `var_set_cell_md` |
| Info | `var_tagof`, `var_sizeof`, `var_rank`, `var_sizeof_md`, `var_valid` |
| Operator | `var_add`, `var_sub`, `var_mul`, `var_div`, `var_mod`, `var_neg`, `var_inc`, `var_dec` |
| Perbandingan | `var_eq`, `var_neq`, `var_lt`, `var_gt`, `var_lte`, `var_gte`, `var_not` |
| Lifetime | `var_acquire`, `var_release`, `var_delete`, `var_valid` |
| Lainnya | `var_iter`, `var_addr`, `var_call_op` |

---

Lanjut belajar kontainer yang menggunakan variant sebagai elemen:

* [Lists](Lists)
* [Linked lists](Linked-lists)
* [Maps](Maps)
* [Pools](Pools)
* [Iterators](Iterators)
