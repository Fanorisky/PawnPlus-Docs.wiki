# General tips and recommendations

Halaman ini berisi kumpulan tips praktis dan kebiasaan baik saat memakai PawnPlus. Kalau halaman lain mengajarkan "apa" dan "bagaimana", halaman ini soal "sebaiknya".

* [Cegah error, jangan tangkap error](#cegah-error)
* [Pakai guard untuk cleanup otomatis](#pakai-guard)
* [Pakai handle untuk berbagi objek](#pakai-handle)
* [Memahami pola penamaan native](#pola-penamaan-native)
* [Selalu pakai versi _safe saat ragu](#versi-safe)

## Cegah error

Hal pertama yang harus dipahami: error handling di PawnPlus **bukan** sistem try/catch. Saat error terjadi, biasanya itu karena pemakaian fungsi yang salah, misalnya index di luar batas, objek yang tidak ada, atau operasi yang tidak didukung.

```
  Filosofi: "cegah" lebih baik daripada "tangkap"
  ┌─────────────────────────────────────────────┐
  │  if(list_size(l) > i)  ← cek dulu             │
  │      x = list_get(l, i);                       │
  │  // bukan: pasrah lalu berharap tidak error   │
  └─────────────────────────────────────────────┘
```

Lakukan pengecekan menyeluruh sebelum operasi: pastikan index valid, objek masih hidup (`list_valid`, `var_valid`), dan operasinya didukung.

## Pakai guard

[Guard](Garbage-collection-and-resource-management#guards) adalah cara menjamin cleanup otomatis objek di scope saat ini. Perhatikan bug halus berikut:

```pawn
new List:l = list_new();
task_await(CreateSomeTask());   // BAHAYA: task bisa dihapus sebelum selesai
list_delete(l);                  // baris ini mungkin TIDAK pernah tercapai -> memory leak
```

Kalau task dari `CreateSomeTask()` dihapus kode lain sebelum selesai, `list_delete` tidak pernah jalan. Solusinya pakai `pawn_guard`:

```pawn
new List:l = list_new();
pawn_guard(l);                   // dijamin dihapus saat scope berakhir, apa pun yang terjadi
task_await(CreateSomeTask());
```

Bahkan kalau task dihapus lebih awal, guard memastikan list tetap dibersihkan.

## Pakai handle

[Handle](Handles) adalah mekanisme lebih canggih untuk mengelola lifetime objek kompleks, terutama saat **berbagi** objek antar fungsi. Handle memungkinkan kamu mengamati lifetime objek sekaligus menghapusnya saat handle dibuang. Bisa digabung dengan guard:

```pawn
stock AsyncProcess(Handle:lh)
{
    task_detach();
    pawn_guard(lh);              // selama fungsi ini jalan, objek dijamin hidup
    new List:l = List:handle_get(lh);
    task_await(CreateSomeTask());
    //...
}

new List:l = list_new();
new Handle:lh = handle_new(l);
AsyncProcess(lh);
```

Setiap fungsi yang butuh objek tertentu meng-acquire handle (lewat `pawn_guard`), mencegah objek dihancurkan. Begitu semua fungsi selesai (melepas handle masing-masing), list otomatis terhapus.

## Pola penamaan native

PawnPlus punya ribuan native, tapi penamaannya **sangat konsisten**. Begitu paham polanya, kamu bisa menebak nama native yang kamu butuhkan tanpa harus menghafal.

**Variant functions** yaitu fungsi yang menerima nilai berbagai tag, biasanya datang dalam 4 varian sesuai tipe yang diterima:

| Suffix | Tipe yang diterima | Contoh |
|--------|--------------------|--------|
| (tidak ada) | satu cell | `var_new(value)` |
| `_arr` | array | `var_new_arr(arr)` |
| `_str` | string (array tanpa tag) | `var_new_str("teks")` |
| `_var` | variant lain | `var_new_var(v)` |
| `_str_s` | dynamic string | `list_add_str_s(l, dynStr)` |

```pawn
native Variant:var_new(AnyTag:value, ...);
native Variant:var_new_arr(const AnyTag:value[], ...);
native Variant:var_new_str(const value[]);
native Variant:var_new_var(ConstVariantTag:value);
```

> `AnyTag` adalah macro yang mengembang ke daftar tag umum. Parameter `tag_id` menerima hasil operator `tagof` maupun `tag_uid`.

## Versi safe

Untuk container yang menyimpan nilai bertag apa pun, selalu ada versi `_safe` yang **mengecek tag** variabel output sebelum mengisi. Pakai ini kalau kamu tidak 100% yakin tipe isinya.

| Versi | Return saat tag tidak cocok |
|-------|------------------------------|
| `_safe` (cell) | `false` (bool) |
| `_arr_safe` / `_str_safe` | `0` |
| `_str_safe_s` (dynamic string) | `STRING_NULL` |

```pawn
new Variant:v = var_new(3.14);
new Float:value;
assert var_get_safe(v, value);   // cek tag dulu, baru isi value
```

> **Aturan praktis:** pakai versi non-safe (`var_get`, `list_get`) hanya kalau kamu **yakin** tipe & index-nya benar (mis. saat kamu sendiri yang baru memasukkannya). Untuk data dari sumber tidak pasti, selalu `_safe`.

---

Topik terkait: [Garbage collection dan resource management](Garbage-collection-and-resource-management), [Handles](Handles), [Variants](Variants), [Maps](Maps).
