# Lists

Ingat masalah array statis yang kita bahas di halaman [Dynamic containers](Dynamic-containers)? Misalnya kamu bikin sistem inventory dengan `new items[MAX_ITEMS][itemEnum];`. Begitu pemain mau bawa lebih banyak item dari `MAX_ITEMS`, kamu mentok. Mau dikecilin, sayang memori. Mau digedein, harus recompile.

**List** adalah jawabannya. Anggap saja List itu seperti "rak buku elastis": kamu bisa terus menumpuk buku tanpa perlu tahu dari awal berapa banyak buku yang akan kamu punya. Raknya otomatis memanjang saat penuh.

Secara internal, List di PawnPlus menggunakan `std::vector` dari C++ yaitu kontainer linear yang ukurannya bisa berubah-ubah. List bersifat **heterogen**: dia bisa menyimpan nilai dengan tipe apa pun karena setiap elemen disimpan sebagai [variant](Variants).

```
  index:    0     1      2       3
          +-----+-----+-------+-------+
  List:   | 10  | 4.5 | "abc" | true  | <- bisa tambah terus ke kanan
          +-----+-----+-------+-------+      (size bertambah otomatis)
            ^ akses by index = O(1) (cepat)
```

* [Membuat dan menghapus list](#membuat-dan-menghapus-list)
* [Menambah elemen](#menambah-elemen)
* [Mengambil elemen](#mengambil-elemen)
* [Mengubah elemen](#mengubah-elemen)
* [Mencari dan menghitung](#mencari-dan-menghitung)
* [Menghapus elemen](#menghapus-elemen)
* [Mengurutkan (sort)](#mengurutkan)
* [Iterasi](#iterasi)
* [Lifetime: deep vs shallow](#lifetime-deep-vs-shallow)
* [Generic list](#generic-list)
* [Daftar native penting](#daftar-native-penting)

## Membuat dan menghapus list

```pawn
new List:l = list_new();   // bikin list kosong
// ... pakai ...
list_delete(l);            // wajib dihapus saat selesai!
```

> **Penting:** List **tidak** di-garbage-collect. Kalau kamu lupa `list_delete`, list itu akan nyangkut di memori selamanya (memory leak). Selalu pasangkan setiap `list_new` dengan `list_delete` atau `list_delete_deep`.

Kamu juga bisa langsung membuat list berisi nilai awal:

```pawn
new List:a = list_new_arr({10, 20, 30});       // dari array
new List:b = list_new_args(1, 2, 3, 4);        // dari daftar argumen
new List:c = list_new_args_str("a", "b", "c"); // dari beberapa string
```

## Menambah elemen

Karena elemen list itu variant, kamu bisa memasukkan nilai jenis apa pun. Pakai keluarga fungsi `list_add`:

```pawn
new List:l = list_new();
list_add(l, true);                  // cell (bool)
list_add_arr(l, Float:{1.0, 2.0});  // array
list_add_str(l, "test");            // string
list_add_var(l, VAR_NULL);          // variant
```

Nilai itu **disalin** ke dalam list. Secara default elemen ditambahkan di akhir, tapi kamu bisa menentukan posisi sisip lewat parameter `index`:

```pawn
list_add(l, 99, 0);   // sisipkan 99 di awal (index 0)
```

Untuk menambah banyak nilai sekaligus, ada `list_add_args`, atau gabungkan dari list/iterator lain dengan `list_add_list` dan `list_add_iter`.

## Mengambil elemen

Mirip dengan variant, ada versi aman dan tidak aman:

```pawn
new List:l = list_new();
list_add(l, true);
list_add_arr(l, Float:{1.0, 2.0});
list_add_str(l, "test");

new bool:b, Float:f[2], s[5];
assert list_get_safe(l, 0, b);        // ambil index 0 ke bool
assert list_get_arr_safe(l, 1, f);    // ambil index 1 ke array float
assert list_get_arr_safe(l, 2, s);    // ambil index 2 ke string
```

Versi cepat tanpa pengecekan: `list_get`, `list_get_arr`, `list_get_str`. Pakai ini hanya kalau kamu yakin tipe dan index-nya valid.

## Mengubah elemen

Beda dengan variant, elemen list bisa ditimpa dengan nilai baru lewat keluarga `list_set`:

```pawn
list_set(l, 0, 123);              // timpa index 0 dengan 123
list_set_str(l, 2, "ganti");      // timpa index 2 dengan string baru
```

> Kamu **tidak** bisa menambah elemen baru lewat `list_set`. Mencoba men-set index di luar batas ukuran list akan gagal. Untuk menambah, gunakan `list_add`.

Untuk mengubah ukuran list secara langsung (dengan nilai padding untuk slot baru), pakai `list_resize`:

```pawn
list_resize(l, 10, 0);   // perbesar jadi 10 elemen, isi sisanya dengan 0
```

## Mencari dan menghitung

```pawn
new idx = list_find(l, 123);        // index pertama yang nilainya 123, -1 jika tidak ada
new last = list_find_last(l, 123);  // index terakhir
new n = list_count(l, 123);         // berapa banyak elemen bernilai 123
```

Ada juga versi berbasis [expression](Expressions) untuk pencarian dengan kondisi kustom: `list_find_if`, `list_count_if`.

## Menghapus elemen

```pawn
list_remove(l, 2);            // hapus elemen di index 2
list_remove_range(l, 1, 3);  // hapus index 1 sampai 2 (end eksklusif)
list_clear(l);               // kosongkan seluruh list
```

Versi `_deep` (`list_remove_deep`, `list_clear_deep`) juga ikut menghapus objek PawnPlus lain yang direferensikan oleh elemen tersebut (lihat bagian Lifetime).

## Mengurutkan

```pawn
list_sort(l);                       // urutkan ascending
list_sort(l, .reverse = true);      // descending
list_sort_expr(l, myCompareExpr);   // urutkan dengan logika kustom (expression)
```

## Iterasi

Ada dua cara menelusuri elemen list.

**Cara pertama** pakai index numerik. Ini cepat karena akses elemen list lewat index hanya butuh waktu konstan (O(1)):

```pawn
for(new i = 0; i < list_size(l); i++)
{
    printf("%d", list_get(l, i));
}
```

**Cara kedua** pakai iterator dengan sintaks `for_list` (mirip range-based for di C++):

```pawn
for_list(i : l)
//for(new Iter:i = list_iter(l); iter_inside(i); iter_move_next(i))
{
    printf("%d", iter_get(i));
}
```

`list_iter` membuat iterator baru yang awalnya menunjuk elemen pertama. Pelajari lebih lanjut di halaman [Iterators](Iterators).

## Lifetime: deep vs shallow

Ini bagian yang sering bikin bingung pemula, jadi mari kita perjelas dengan contoh.

Semua variant yang **disimpan langsung** (cell, array, atau null) di dalam list akan ikut terhapus saat list dihapus. Tapi **referensi** ke objek PawnPlus lain (seperti list lain) **tidak** ikut terhapus, karena objek itu punya lifetime sendiri:

```
  list_delete(l):                  list_delete_deep(l):
  +-----+-----+                    +-----+-----+
  |  1  | [l2]| --> X (l hapus)    |  1  | [l2]| --> X
  +-----+-----+      |             +-----+-----+      |
                     v                                v
                  [ l2 ]  masih hidup            [ l2 ] ikut terhapus
```

```pawn
new List:l = list_new();
new List:l2 = list_new();
list_add(l, l2);          // l2 disimpan sebagai REFERENSI
list_delete(l);
assert list_valid(l2);    // l2 MASIH ADA, harus dihapus manual
```

Kalau kamu mau menghapus list beserta semua objek yang "dimiliki"-nya secara rekursif, pakai `list_delete_deep`:

```pawn
new List:l = list_new();
new List:l2 = list_new();
list_add(l, l2);
list_delete_deep(l);
assert !list_valid(l2);   // l2 ikut terhapus
```

> **Aturan praktis:** pakai `list_delete_deep` kalau list itu adalah "pemilik tunggal" objek-objek di dalamnya. Pakai `list_delete` kalau objek-objek di dalamnya masih dipakai di tempat lain.

## Generic list

Secara default list bisa menyimpan apa saja. Tapi kamu bisa membatasi tipenya saat compile agar lebih aman, dengan **generic list** (butuh `PP_SYNTAX_GENERIC`):

```pawn
new List<Float>:l = list_new<Float>();
list_add<Float>(l, 1.0);
list_add<Float>(l, 1.1);
list_add<Float>(l, true);   // tag mismatch -> ketahuan saat compile
new Float:f = list_get<Float>(l, 1);
```

Pembatasan ini cuma ada di compile-time. Kalau kamu me-retag list ke tag dasarnya (`List:`), kamu bisa menyusupkan nilai tipe lain lagi, jadi gunakan dengan hati-hati.

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat/hapus | `list_new`, `list_new_arr`, `list_new_args`, `list_clone`, `list_delete`, `list_delete_deep`, `list_valid` |
| Menambah | `list_add`, `list_add_arr`, `list_add_str`, `list_add_var`, `list_add_list`, `list_add_iter`, `list_add_args` |
| Ambil | `list_get`, `list_get_arr`, `list_get_str`, `list_get_var`, `list_get_safe`, `list_get_arr_safe` |
| Set | `list_set`, `list_set_arr`, `list_set_str`, `list_set_var`, `list_set_cell` |
| Ukuran | `list_size`, `list_capacity`, `list_reserve`, `list_resize`, `list_clear`, `list_clear_deep` |
| Cari/hitung | `list_find`, `list_find_last`, `list_find_if`, `list_count`, `list_count_if` |
| Hapus | `list_remove`, `list_remove_range`, `list_remove_if`, `list_remove_deep` |
| Urut | `list_sort`, `list_sort_expr` |
| Info/iter | `list_tagof`, `list_sizeof`, `list_iter` |

---

Kontainer terkait: [Linked lists](Linked-lists), [Maps](Maps), [Pools](Pools), [Iterators](Iterators), [Variants](Variants).
