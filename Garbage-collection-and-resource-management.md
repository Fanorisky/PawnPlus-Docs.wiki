# Garbage collection dan resource management

Kamu mungkin sudah memperhatikan dua pola berbeda di halaman-halaman sebelumnya:

* [List](Lists), [Map](Maps), [Pool](Pools) **harus** dihapus manual (`list_delete`, dst).
* [String](Strings), [Variant](Variants), [Iterator](Iterators), [Handle](Handles) malah hilang sendiri kalau kamu tidak "menguncinya".

Kenapa beda? Karena yang kelompok kedua dikelola oleh **garbage collector** (GC). Memahami cara kerja GC ini WAJIB supaya kodemu tidak bocor memori atau, sebaliknya, tidak kehilangan data secara tak terduga.

> **Penting:** Hanya **string, variant, iterator, dan handle** yang terpengaruh garbage collection. Objek lain (list, map, pool, linked list, task) memakai cara lain untuk mengelola lifetime-nya.

* [Kenapa perlu garbage collection?](#kenapa-perlu-gc)
* [Kapan GC mengumpulkan sampah?](#kapan-gc-mengumpulkan)
* [Local pool vs global pool](#local-pool-vs-global-pool)
* [acquire dan release](#acquire-dan-release)
* [Guards: cara paling aman](#guards)
* [Menyimpan GC-object dalam container](#menyimpan-gc-object-dalam-container)
* [Daftar native penting](#daftar-native-penting)

## Kenapa perlu GC

Objek seperti hasil operasi string itu bersifat **sementara**. Contohnya `a + b + c` membuat beberapa string perantara. Kalau kamu harus menghapus semua string perantara itu manual, kodemu akan penuh `str_delete` dan rawan bocor.

GC menyelesaikan ini: objek sementara otomatis dibersihkan tanpa kamu lacak. Aman juga untuk di-return dari fungsi atau di-pass ke fungsi lain, karena selama belum disimpan permanen, dia tidak akan dibersihkan terlalu cepat.

## Kapan GC mengumpulkan

Beda dengan GC di bahasa lain yang jalan kapan saja, GC PawnPlus **deterministik**. Pengumpulan terjadi setiap kali **supercontext saat ini berakhir** yaitu saat top-level callback selesai dieksekusi dan server lanjut tanpa ada kode Pawn lain yang berjalan.

```
  OnPlayerConnect() dipanggil  <-- supercontext mulai
  {
      new String:s = @("hai");  <-- s dibuat di local pool
      ...
  }                             <-- callback selesai
  --------------------------------------------------
  GC jalan di sini  --> semua object di local pool (termasuk s) DIHAPUS
```

Kamu juga bisa memaksa pengumpulan kapan saja dengan `pp_collect`.

> **Hati-hati:** GC ini **agresif**. Begitu titik pengumpulan tiba, objek dihancurkan **walaupun masih dipakai**, kecuali kamu pindahkan ke global pool.

## Local pool vs global pool

GC-object hidup di salah satu dari dua "pool":

```
  +------------------+         acquire (0 -> 1)        +-------------------+
  |   LOCAL POOL     |  ----------------------------> |   GLOBAL POOL     |
  | (kena GC)        |  <---------------------------- | (TIDAK kena GC)   |
  | refcount = 0     |         release (1 -> 0)        | refcount >= 1     |
  +------------------+                                 +-------------------+
```

* **Local pool** — objek di sini akan dikumpulkan GC. Semua objek baru lahir di sini dengan reference count = 0.
* **Global pool** — objek di sini **tidak pernah** dihapus GC, walaupun tidak dipakai.

Perpindahan diatur dengan **reference counting**: saat reference count naik dari 0 ke 1, objek pindah ke global pool; saat turun dari 1 ke 0, kembali ke local pool. GC hanya menghapus objek yang reference count-nya 0.

## acquire dan release

Untuk menyimpan objek secara permanen (misalnya di variabel global), panggil `acquire`. Saat tidak butuh lagi, panggil `release`.

Tanpa acquire, objek hilang setelah callback:

```pawn
new String:text;
main()
{
    text = str_new_static("String");   // lahir di local pool
    assert str_is_valid(text);          // masih ada di dalam main
}                                        // setelah main return, text DIKUMPULKAN

public Callback()
{
    assert !str_is_valid(text);          // sudah tidak ada!
}
```

Dengan acquire, objek bertahan:

```pawn
new String:text;
main()
{
    text = str_new_static("String");
    str_acquire(text);                  // masuk global pool
}                                        // TIDAK dikumpulkan

public Callback()
{
    assert str_is_valid(text);           // masih ada
    str_release(text);                   // turunkan refcount
    assert str_is_valid(text);           // release TIDAK langsung menghapus
}                                        // baru dihapus setelah ini
```

Setiap fungsi boleh memanggil `str_acquire` saat perlu menyimpan, dan `str_release` saat selesai. **Tidak perlu** menghapus string secara eksplisit.

## Guards

Pada kode asinkron atau kode yang menangani error, memanggil acquire/release manual jadi ribet dan rawan lupa. **`pawn_guard`** menyelesaikan ini: objek dilindungi selama durasi context, dan otomatis di-release saat context berakhir (termasuk kalau terjadi error).

```pawn
main()
{
    new String:str = str_new_static("String");
    pawn_guard(str);          // setara str_acquire
    wait_ms(1000);            // tanpa guard, str hilang karena supercontext berakhir saat wait
    assert str_valid(str);    // dengan guard, str aman
}                              // context berakhir -> str_release otomatis -> str jadi collectible
```

Guard terikat ke context. Kalau context di-pause, guard tetap ada. Kalau context dihancurkan (return atau error), semua guard yang terikat ikut hancur.

> **Aturan praktis:** untuk kode async (yang ada `await`/`wait_ms`), selalu pakai `pawn_guard` ketimbang acquire/release manual. Lebih aman terhadap error.

## Menyimpan GC-object dalam container

Saat kamu menambahkan GC-object ke container, kamu harus `acquire` dulu supaya tidak dihapus lebih awal. `list_delete_deep` menganggap dirinya **pemilik** semua elemen, jadi dia akan me-release tiap elemen.

```pawn
new List:l = list_new();
main()
{
    list_add(l, str_acquire(str_new_static("String")));   // acquire dulu
}
public Callback()
{
    list_delete_deep(l);   // me-release semua elemen
}
```

Ada tiga cara berbeda menyimpan objek dalam container, dengan efek lifetime berbeda. Ini contoh perbandingannya:

```pawn
new List:l = list_new();
new List:a = list_new(), List:b = list_new(), List:c = list_new();

list_add(l, a);                              // a: ditambahkan biasa (dimiliki list)
list_add(l, handle_acquire(handle_new(b)));  // b: dibungkus handle
list_add(l, pawn_ref<List>(c));              // c: sebagai Ref<List> (lifetime diabaikan)
list_delete_deep(l);

assert !list_valid(a);   // a dianggap bagian list -> ikut terhapus
assert list_valid(b);    // b dilindungi handle yang belum dikumpulkan
assert list_valid(c);    // c tidak di-release sama sekali

pp_collect();

assert !list_valid(b);   // handle akhirnya dikumpulkan -> b ikut terhapus
assert list_valid(c);    // c tetap ada
```

Ringkasannya:

| Cara simpan | Lifetime objek | Untuk apa |
|-------------|----------------|-----------|
| Langsung (`list_add(l, x)`) | dimiliki & dihapus oleh container | composition (objek bagian dari container) |
| Dibungkus `Handle` | mengikuti lifetime handle | shared ownership dengan pelacakan |
| `Ref<Tag>` (mis. `pawn_ref<List>`) | diabaikan total, jadi opaque reference | association saja (cuma "menunjuk", bukan memiliki) |

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Kontrol GC | `pp_collect`, `pp_num_strings`, `pp_num_variants`, `pp_num_iters` |
| String | `str_acquire`, `str_release`, `str_is_valid` |
| Variant | `var_acquire`, `var_release` |
| Iterator | `iter_acquire`, `iter_release` |
| Handle | `handle_acquire`, `handle_release`, `handle_new` |
| Guard & ref | `pawn_guard`, `pawn_ref` |

---

Topik terkait: [Handles](Handles), [Strings](Strings), [Variants](Variants), [Iterators](Iterators), [Tasks](Tasks).
