# Pools

Ini dia kontainer yang paling pas untuk menggantikan pola lama `new data[MAX][enum];` yang kita keluhkan di halaman [Dynamic containers](Dynamic-containers).

Bayangkan **Pool** itu seperti **loker di stasiun**. Tiap loker punya nomor (index). Saat kamu menitipkan barang, kamu dapat nomor loker yang kosong. Saat kamu ambil barang dan kosongkan loker, nomor itu jadi tersedia lagi untuk orang lain, **tapi nomor loker orang lain tidak berubah**. Kamu selalu bisa mengakses barangmu dengan menyebut nomor lokernya.

Secara teknis, Pool adalah kumpulan elemen heterogen yang **bisa diidentifikasi lewat index dan bisa ditelusuri** pada dasarnya sebuah multiset linear yang terindeks. Saat objek baru ditambahkan, dia diberi index unik yang sebelumnya belum terpakai. Menambah atau menghapus elemen **tidak mengubah index elemen lain**, dan menyisakan "celah" (gap) bila perlu.

```
  index:  0      1      2      3
        +-----+-----+-----+-----+
        |  A  |  B  |  C  |  D  |
        +-----+-----+-----+-----+
                 |
                 v  pool_remove(p, 1)
        +-----+-----+-----+-----+
        |  A  | gap |  C  |  D  |   <- index C & D TIDAK berubah,
        +-----+-----+-----+-----+      slot 1 jadi "gap" yang siap dipakai ulang
```

Bandingkan dengan List, di mana menghapus index 1 akan menggeser C->1, D->2 (index berubah).

* [Kenapa pool, bukan list?](#kenapa-pool-bukan-list)
* [Operasi dasar](#operasi-dasar)
* [Iterasi](#iterasi)
* [Ordered vs unordered pool](#ordered-vs-unordered-pool)
* [Perbandingan kompleksitas](#perbandingan-kompleksitas)
* [Lifetime](#lifetime)
* [Generic pool](#generic-pool)
* [Daftar native penting](#daftar-native-penting)

## Kenapa pool, bukan list?

Perbedaan kunci dengan [List](Lists): di list, kalau kamu hapus elemen index 2, semua elemen setelahnya **bergeser** turun (index 3 jadi 2, dst). Index berubah! Di pool, menghapus index 2 hanya menyisakan **celah kosong** di index 2, sedangkan index lain tetap.

Ini PENTING untuk sistem entitas. Misalnya kamu simpan data pohon yang bisa ditanam pemain:

```pawn
new Pool:trees = pool_new();
new id = pool_add(trees, ...);   // id ini stabil, tidak akan berubah
// simpan id ini di object/marker
// nanti saat pohon ditebang:
pool_remove(trees, id);          // index lain TIDAK terpengaruh
```

Kalau kamu pakai list, menghapus satu pohon akan menggeser semua id pohon lain dan menghancurkan semua referensi yang sudah kamu simpan. Pool menyelesaikan masalah ini.

## Operasi dasar

```pawn
new Pool:p = pool_new();
new a = pool_add(p, 1);    // dapat index a
new b = pool_add(p, 2);    // dapat index b
assert pool_size(p) == 2;

assert pool_remove(p, a);  // hapus elemen di index a -> sisakan celah
assert pool_get(p, b) == 2; // index b TETAP valid
assert pool_remove(p, b);
assert pool_size(p) == 0;
pool_delete(p);
```

Saat elemen baru ditambahkan, semua celah (slot kosong) dipakai dulu sebelum pool diperbesar. `pool_add` tidak selalu mengembalikan index terkecil yang tersedia, itu tergantung implementasi (lihat [ordered vs unordered](#ordered-vs-unordered-pool)).

Kamu juga bisa men-set nilai di index mana pun secara langsung dengan `pool_set`:

```pawn
pool_set(p, 10, 1);   // set index 10 = 1 (index 0-9 ikut diinisialisasi)
```

> **Tips performa:** kalau kamu sudah tahu perkiraan jumlah maksimum elemen, inisialisasi kapasitas awal lewat `pool_new(capacity)` atau `pool_resize`. Ini menghindari resize berulang saat slot penuh, dan menjaga iterator yang ada tetap valid. Hati-hati: men-set index sangat besar (`pool_set(p, 999999, ...)`) memaksa alokasi memori besar karena semua slot di bawahnya harus diinisialisasi.

## Iterasi

Iterasi pool mirip kontainer lain, tapi lebih efisien dalam melewati slot kosong dibanding list yang memakai `VAR_NULL` sebagai penanda gap:

```pawn
new Pool:p = pool_new();
pool_set(p, 10, 1);
pool_set(p, 20, 2);
pool_set(p, 30, 3);

for_pool(it : p)
{
    print_s(str_val(it));
}
```

Iterasi bisa mulai dari index terendah yang ada, walau ini tidak selalu dijamin setelah beberapa elemen ditambah/dihapus.

## Ordered vs unordered pool

Ada dua implementasi pool dengan antarmuka yang sama.

**Unordered pool (default)** secara internal menyimpan dua linked list: satu untuk slot terpakai, satu untuk slot kosong. Mengubah status slot memindahkannya antar dua list itu. Akibatnya, slot pertama yang dipertimbangkan (untuk iterasi atau untuk `pool_add`) adalah slot yang **paling dulu di-link**, bukan yang index-nya terkecil.

```pawn
new Pool:p = pool_new();
pool_add(p, 1), pool_add(p, 2), pool_add(p, 3);
pool_remove(p, 1);
pool_remove(p, 0);
assert pool_add(p, 4) == 1;   // bukan 0!
assert pool_add(p, 5) == 0;
```

**Ordered pool** menjamin index terkecil selalu dipilih, dengan sedikit penalti performa (tapi tetap lebih baik daripada lookup list). Implementasinya pakai struktur pohon dari blok-blok, di mana tiap blok mewakili pangkat 4 elemen, sehingga mencari blok kosong/penuh hanya butuh menelusuri `log_4 n` blok.

```pawn
new Pool:p = pool_new();
pool_set_ordered(p, true);
pool_add(p, 1), pool_add(p, 2), pool_add(p, 3);
pool_remove(p, 1);
pool_remove(p, 0);
assert pool_add(p, 4) == 0;   // index terkecil dijamin
assert pool_add(p, 5) == 1;
```

## Perbandingan kompleksitas

| Container | Indexing | Menambah | Menghapus | Beban iterasi |
|-----------|----------|----------|-----------|---------------|
| List (`VAR_NULL` untuk slot kosong) | O(1) | O(n) | O(1) | O(1) |
| Unordered pool | O(1) | O(1) | O(1) | 0 |
| Ordered pool | O(1) | O(log n) | O(log n) | O(log n) |

Kesimpulan: kalau kamu butuh slot stabil dan tidak peduli urutan index, **unordered pool** adalah pilihan tercepat. Kalau kamu butuh index terkecil selalu dipakai ulang (misalnya untuk meniru perilaku ID SA-MP), pakai **ordered pool**.

## Lifetime

Seperti kontainer besar lainnya, pool **tidak** di-garbage-collect:

```pawn
pool_delete(p);        // hapus pool saja
pool_delete_deep(p);   // hapus pool + objek yang direferensikan (rekursif)
```

## Generic pool

Pool biasanya dipakai untuk objek kompleks, tapi versi generic tetap bisa dipakai (butuh `PP_SYNTAX_GENERIC`):

```pawn
new Pool<Float>:p = pool_new<Float>();
pool_add<Float>(p, 1.5);
```

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat/hapus | `pool_new`, `pool_clone`, `pool_delete`, `pool_delete_deep`, `pool_valid` |
| Menambah | `pool_add`, `pool_add_arr`, `pool_add_str`, `pool_add_var` |
| Ambil | `pool_get`, `pool_get_arr`, `pool_get_var`, `pool_get_safe`, `pool_has` |
| Set | `pool_set`, `pool_set_arr`, `pool_set_str`, `pool_set_var`, `pool_set_cell` |
| Hapus | `pool_remove`, `pool_remove_range`, `pool_remove_if`, `pool_clear`, `pool_clear_deep` |
| Ukuran/urutan | `pool_size`, `pool_resize`, `pool_capacity`, `pool_reserve`, `pool_set_ordered`, `pool_is_ordered` |
| Cari/hitung | `pool_find`, `pool_find_if`, `pool_count`, `pool_count_if`, `pool_tagof`, `pool_sizeof` |
| Iterasi | `pool_iter`, `pool_iter_at` |

---

Kontainer terkait: [Lists](Lists), [Linked lists](Linked-lists), [Maps](Maps), [Iterators](Iterators), [Variants](Variants).
