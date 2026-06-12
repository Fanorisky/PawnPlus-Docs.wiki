# Linked lists

Kalau [List](Lists) biasa itu ibarat "rak buku" di mana semua buku berjajar rapi dan bersebelahan, maka **Linked list** itu seperti "perburuan harta karun". Tiap elemen tidak harus bersebelahan di memori, tapi tiap elemen memegang petunjuk ke elemen tetangganya: "elemen berikutnya ada di sini, elemen sebelumnya ada di situ".

Secara internal, Linked list menggunakan `std::list<std::shared_ptr>` dari C++. Sama seperti List, dia heterogen (bisa menyimpan tipe campuran lewat [variant](Variants)) dan ukurannya dinamis.

```
  +-----+      +-----+      +-----+      +-----+
  |  1  |<---->|  3  |<---->|  3  |<---->|  4  |
  +-----+      +-----+      +-----+      +-----+
   tiap node menyimpan "link" ke node sebelum & sesudahnya

  sisip "2" di tengah = cukup ubah 2 link, node lain TIDAK bergeser:
  +-----+      +-----+      +-----+
  |  1  |<---->|  2  |<---->|  3  | ...
  +-----+      +-----+      +-----+
```

* [Kapan pakai linked list, bukan list biasa?](#kapan-pakai-linked-list)
* [Operasi dasar](#operasi-dasar)
* [Kekuatan utama: sisip & hapus di tengah](#kekuatan-utama)
* [Iterasi](#iterasi)
* [Lifetime](#lifetime)
* [Generic linked list](#generic-linked-list)
* [Daftar native penting](#daftar-native-penting)

## Kapan pakai linked list

Ini pertanyaan paling penting. List biasa dan linked list sama-sama kontainer linear dinamis, tapi karakter performanya berbeda:

| Operasi | List biasa | Linked list |
|---------|-----------|-------------|
| Akses elemen ke-N (by index) | **Cepat** O(1) | Lambat O(n) |
| Sisip/hapus di tengah | Lambat O(n) | **Cepat** O(1) (kalau punya iterator) |
| Sisip/hapus di akhir | Cepat | Cepat |

Aturan singkatnya:

* **Banyak akses acak by index?** Pakai [List](Lists) biasa.
* **Banyak menyisipkan/menghapus di tengah-tengah, dan kamu jarang butuh akses by index?** Pakai Linked list.

Contoh kasus cocok untuk linked list: antrian event yang sering disisipi dan dihapus di posisi tengah, misalnya daftar waypoint NPC yang dinamis, atau queue task yang bisa di-cancel di tengah.

## Operasi dasar

Menambah elemen mirip dengan [List biasa](Lists#menambah-elemen):

```pawn
new LinkedList:ll = linked_list_new();
linked_list_add(ll, true);                  // cell
linked_list_add_arr(ll, Float:{1.0, 2.0});  // array
linked_list_add_str(ll, "test");            // string
linked_list_add_var(ll, VAR_NULL);          // variant
linked_list_delete(ll);                     // jangan lupa hapus!
```

Operasi yang membutuhkan index (seperti `linked_list_get(ll, index)`) tetap tersedia, tapi **lebih lambat** karena algoritmanya harus menelusuri dari awal sampai ketemu elemen yang dimaksud.

## Kekuatan utama

Keunggulan utama linked list: kamu bisa menambah atau menghapus elemen di mana saja **tanpa perlu menggeser elemen lain** di memori, dan **tanpa membatalkan iterator** yang sudah ada.

```pawn
new LinkedList:ll = linked_list_new();
linked_list_add_args(ll, 1, 3, 3, 4);
assert linked_list_size(ll) == 4;

new Iter:first = linked_list_iter(ll);
new Iter:last  = iter_to_last(linked_list_iter(ll));
assert iter_get(first) == 1 && iter_get(last) == 4;

// sisipkan 2 di posisi tengah
new Iter:test = linked_list_iter(ll);
iter_move_next(test);            // sekarang menunjuk elemen kedua (3)
assert iter_get(test) == 3;
iter_insert(test, 2);            // sisipkan 2 di sini
assert iter_get(first) == 1 && iter_get(last) == 4;  // first & last TETAP valid

// hapus elemen
iter_to_last(test);
iter_move_previous(test);
iter_erase(test);
assert iter_get(first) == 1 && iter_get(last) == 4;  // masih valid
```

Perhatikan: iterator `first` dan `last` tetap valid meskipun kita menyisip dan menghapus di tengah. Inilah yang tidak bisa dijamin oleh List biasa.

## Iterasi

```pawn
for_linked_list(it : ll)
{
    print_s(str_val(it));   // 1 2 3 4
}
```

Pelajari iterator lebih dalam di halaman [Iterators](Iterators).

## Lifetime

Sama seperti List, linked list **tidak** di-garbage-collect dan harus dikelola manual:

```pawn
linked_list_delete(ll);       // hapus list saja
linked_list_delete_deep(ll);  // hapus list + objek yang direferensikan (rekursif)
```

Aturan deep vs shallow-nya sama persis dengan [List biasa](Lists#lifetime-deep-vs-shallow): gunakan `linked_list_delete_deep` kalau linked list ini pemilik tunggal objek-objek di dalamnya.

## Generic linked list

Bisa dibatasi ke satu tag saat compile-time (butuh `PP_SYNTAX_GENERIC`):

```pawn
new LinkedList<Float>:ll = linked_list_new<Float>();
linked_list_add<Float>(ll, 1.0);
linked_list_add<Float>(ll, 1.1);
linked_list_add<Float>(ll, true);   // tag mismatch

for_linked_list_of<Float>(it : ll)
{
    print_s(str_val(it));
}
```

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat/hapus | `linked_list_new`, `linked_list_new_arr`, `linked_list_new_args`, `linked_list_clone`, `linked_list_delete`, `linked_list_delete_deep`, `linked_list_valid` |
| Menambah | `linked_list_add`, `linked_list_add_arr`, `linked_list_add_str`, `linked_list_add_var`, `linked_list_add_linked_list`, `linked_list_add_iter`, `linked_list_add_args` |
| Ambil | `linked_list_get`, `linked_list_get_arr`, `linked_list_get_var`, `linked_list_get_safe` |
| Set | `linked_list_set`, `linked_list_set_arr`, `linked_list_set_str`, `linked_list_set_var`, `linked_list_set_cell` |
| Hapus | `linked_list_remove`, `linked_list_remove_deep`, `linked_list_remove_if`, `linked_list_clear`, `linked_list_clear_deep` |
| Cari/hitung | `linked_list_count`, `linked_list_count_if` |
| Info/iter | `linked_list_size`, `linked_list_tagof`, `linked_list_sizeof`, `linked_list_iter` |

---

Kontainer terkait: [Lists](Lists), [Maps](Maps), [Pools](Pools), [Iterators](Iterators), [Variants](Variants).
