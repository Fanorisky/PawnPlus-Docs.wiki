# Iterators

Kalau semua kontainer (List, Linked list, Map, Pool) itu berbeda-beda bentuknya, bagaimana cara menelusuri isinya dengan cara yang seragam? Jawabannya: **Iterator**.

Anggap iterator itu seperti **jari telunjuk yang menunjuk satu elemen** di dalam kontainer. Kamu bisa menggeser jari itu maju-mundur, membaca elemen yang ditunjuk, mengubahnya, menyisipkan elemen baru, atau menghapus elemen yang ditunjuk. Dan yang hebat: cara menggerakkan "jari" ini **sama persis** untuk semua jenis kontainer.

Iterator adalah objek mirip [variant](Variants) yang berisi referensi ke sebuah kontainer plus posisi di dalamnya. Semua iterator berbagi set operasi dasar yang sama, jadi iterator list dan iterator map dimanipulasi dengan fungsi yang sama.

```
                iter_move_next(i) -->
            +-----+-----+-----+-----+
  List:     | 10  | 20  | 30  | 40  |
            +-----+-----+-----+-----+
               ^
               i (menunjuk elemen ke-0)

  iter_get(i) -> 10 ... iter_move_next(i) ... iter_get(i) -> 20
```

* [Konsep dasar](#konsep-dasar)
* [Inside vs outside](#inside-vs-outside)
* [Pergerakan](#pergerakan)
* [Membaca dan mengubah nilai](#membaca-dan-mengubah-nilai)
* [Iterator map: key dan value](#iterator-map-key-dan-value)
* [Menyisip dan menghapus](#menyisip-dan-menghapus)
* [Iterator otomatis batal saat kontainer berubah](#iterator-otomatis-batal)
* [Iterator spesial (range, repeat, filter, project)](#iterator-spesial)
* [Lifetime](#lifetime)
* [Generic iterator](#generic-iterator)
* [Daftar native penting](#daftar-native-penting)

## Konsep dasar

```pawn
new List:l = list_new();
list_add(l, 1);
list_add(l, 2);
list_add(l, 3);

new Iter:i = list_iter(l);   // menunjuk elemen pertama
assert iter_get(i) == 1;
iter_move_next(i);           // geser ke elemen berikutnya
assert iter_get(i) == 2;
iter_erase(i);               // hapus elemen yang ditunjuk
assert iter_get(i) == 3 && list_size(l) == 2;
iter_insert(i, 4);           // sisipkan 4 di posisi ini
assert list_get(l, 1) == 4 && list_size(l) == 3;
```

## Inside vs outside

Beda dengan C++ yang punya konsep iterator "end", PawnPlus memakai konsep **inside / outside**. Iterator bisa berada "di dalam" kontainer (menunjuk elemen valid) atau "di luar" (tidak menunjuk apa-apa). Cek dengan `iter_inside`:

```
  inside  -> menunjuk elemen valid:      outside -> tidak menunjuk apa-apa:
  +-----+-----+-----+                    +-----+-----+-----+
  | 10  | 20  | 30  |                    | 10  | 20  | 30  |  [_]
  +-----+-----+-----+                    +-----+-----+-----+   ^
           ^                                                   i (di luar)
           i   iter_inside(i) == true        iter_inside(i) == false
```


```pawn
for_list(i : l)   // makro ini otomatis loop selama iter_inside(i) true
{
    printf("%d", iter_get(i));
}
```

Menyisipkan elemen lewat iterator yang "outside" akan menambahkannya di akhir kontainer. `iter_reset` mengembalikan iterator ke posisi "outside".

## Pergerakan

Iterator mendukung gerakan relatif maupun absolut:

```pawn
iter_move_next(i);        // maju 1 langkah
iter_move_next(i, 3);     // maju 3 langkah
iter_move_previous(i);    // mundur 1 langkah
iter_to_first(i);         // loncat ke elemen pertama
iter_to_last(i);          // loncat ke elemen terakhir
iter_reset(i);            // ke posisi "outside"
```

Iterator juga mendukung perbandingan dan kloning. Dua iterator dianggap sama (`iter_eq`) kalau menunjuk posisi yang sama di kontainer yang sama. `iter_clone` membuat salinan iterator.

## Membaca dan mengubah nilai

```pawn
new val = iter_get(i);              // baca cell
new arr[8]; iter_get_arr(i, arr);   // baca array
new safeVal;
if(iter_get_safe(i, safeVal)) { }   // baca dengan pengecekan tag

iter_set(i, 99);                    // timpa nilai yang ditunjuk
iter_set_str(i, "halo");            // timpa dengan string
```

## Iterator map: key dan value

Iterator dari [Map](Maps) istimewa karena setiap elemen punya **key dan value**. Gunakan keluarga `iter_get_key` dan `iter_get_value`:

```pawn
for_map(i : m)
{
    new c, Float:f;
    // baca KEY
    if(iter_get_key_safe(i, c)) printf("%d", c);
    else if(iter_get_key_safe(i, f)) printf("%f", f);
    print("=>");
    // baca VALUE
    if(iter_get_value_safe(i, c)) printf("%d", c);
    else if(iter_get_value_safe(i, f)) printf("%f", f);
}
```

Catatan: `iter_get` dan `iter_get_value` itu identik (value adalah default). Key hanya bisa dibaca, tidak bisa diubah lewat iterator.

## Menyisip dan menghapus

```pawn
iter_insert(i, 100);     // sisipkan nilai di posisi iterator
iter_erase(i);           // hapus elemen yang ditunjuk
iter_erase(i, true);     // hapus, tapi iterator "stay" di posisi
```

Tidak semua kontainer mendukung semua operasi. Cek kemampuannya dulu:

```pawn
if(iter_can_insert(i)) iter_insert(i, 5);
if(iter_can_erase(i))  iter_erase(i);
if(iter_can_reset(i))  iter_reset(i);
```

## Iterator otomatis batal

Setiap iterator tahu kontainer-nya, dan diberi tahu kalau kontainer itu dihapus. Iterator-nya tetap ada (`iter_valid`), tapi tidak lagi terhubung (`iter_linked` jadi false):

```pawn
new List:l = list_new();
new Iter:i = list_iter(l);
assert iter_valid(i) && iter_linked(i);
list_delete(l);
assert iter_valid(i) && !iter_linked(i);  // masih valid, tapi tidak terhubung
```

> **Hati-hati:** memodifikasi kontainer (menambah/menghapus elemen) **otomatis membatalkan** semua iterator yang ada pada kontainer itu (perilakunya seperti `iter_reset`), sehingga gerakan absolut masih bisa dilakukan tapi posisinya hilang:

```pawn
new List:l = list_new();
list_add(l, 1);
new Iter:i = list_iter(l);
assert iter_inside(i);
list_add(l, 2);            // kontainer berubah!
assert !iter_inside(i);    // iterator jadi "outside"
```

Pengecualian: [Linked list](Linked-lists) tidak membatalkan iterator saat disisip/dihapus di tengah, itulah keunggulan utamanya.

## Iterator spesial

PawnPlus menyediakan iterator yang **tidak terikat** pada kontainer manapun, berguna untuk loop dan transformasi data:

```pawn
new Iter:r = iter_range(0, 10);       // angka 0..9
new Iter:r2 = iter_range(0, 10, 2);   // 0,2,4,6,8 (skip 2)
new Iter:rep = iter_repeat(7, 5);     // angka 7 sebanyak 5 kali
```

Ada juga iterator yang membungkus iterator lain dengan [expression](Expressions):

```pawn
new Iter:f = iter_filter(it, predikatExpr);   // hanya elemen yang lolos predikat
new Iter:p = iter_project(it, transformExpr); // transformasi tiap elemen
```

## Lifetime

Lifetime iterator dikelola mirip string dan variant karena biasanya hanya dipakai sementara. Kalau iterator perlu bertahan lama, pakai `iter_acquire` dan `iter_release`:

```pawn
new Iter:i = iter_acquire(list_iter(l));
// ... simpan & pakai lama ...
iter_release(i);
```

Kalau kontainer tempat iterator menunjuk dihapus, lifetime iterator itu sendiri tidak terpengaruh (objeknya tetap ada sampai di-release/GC). Detail di halaman [Garbage collection dan resource management](Garbage-collection-and-resource-management).

## Generic iterator

List dan map generic menghasilkan iterator generic yang punya pengaman tipe saat compile:

```pawn
new List<Float>:l = list_new<Float>();
list_add<Float>(l, 1.0);
list_add<Float>(l, 2.0);
list_add<Float>(l, 3.0);

for_list_of<Float>(i : l)
{
    printf("%f", iter_get<Float>(i));   // tipe terjamin Float
}
```

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Status | `iter_valid`, `iter_linked`, `iter_inside`, `iter_empty`, `iter_eq`, `iter_type` |
| Pergerakan | `iter_move_next`, `iter_move_previous`, `iter_to_first`, `iter_to_last`, `iter_reset` |
| Baca value | `iter_get`, `iter_get_arr`, `iter_get_str`, `iter_get_var`, `iter_get_safe` |
| Tulis value | `iter_set`, `iter_set_arr`, `iter_set_str`, `iter_set_var`, `iter_set_cell` |
| Key (map) | `iter_get_key`, `iter_get_key_safe`, `iter_get_value`, `iter_get_value_safe` |
| Sisip/hapus | `iter_insert`, `iter_insert_arr`, `iter_insert_str`, `iter_erase`, `iter_erase_deep` |
| Kemampuan | `iter_can_reset`, `iter_can_insert`, `iter_can_erase` |
| Spesial | `iter_range`, `iter_repeat`, `iter_filter`, `iter_project`, `iter_clone`, `iter_swap` |
| Lifetime | `iter_acquire`, `iter_release`, `iter_delete` |
| Info | `iter_tagof`, `iter_sizeof`, `iter_rank` |

---

Kembali ke kontainer: [Lists](Lists), [Linked lists](Linked-lists), [Maps](Maps), [Pools](Pools), [Variants](Variants).
