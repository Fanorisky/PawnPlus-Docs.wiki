Pernah nggak sih kamu bikin kode yang harus nyimpen banyak data untuk berbagai entitas? Misalnya, saat kamu bikin sistem menanam tanaman, atau sistem kendaraan aktif, biasanya kamu akan membuat struktur seperti:

```pawn
new treeData[MAX_TREE][treeEnum];
new vehicleData[MAX_ACTIVE_VEH][vehicleEnum];
```

Struktur seperti ini umum banget di Pawn: kita pakai array dua dimensi, dengan ukuran maksimum yang sudah ditentukan lewat konstanta seperti `MAX_TREE` atau `MAX_ACTIVE_VEH`.

Masalahnya, pendekatan ini punya keterbatasan:

* Ukuran datanya **statis**, jadi kalau butuh lebih banyak entitas, kamu harus mengubah definisinya dan *recompile*.
* Kamu harus **mengelola indeks secara manual**, misalnya cari slot kosong, tandai slot yang sedang aktif, dan lain-lain.
* Tidak fleksibel jika digunakan untuk sistem yang sifatnya dinamis atau berubah-ubah jumlahnya.

Nah, di sinilah **Dynamic Container dari PawnPlus** bisa sangat membantu.

Bahasa Pawn memiliki dukungan yang sangat terbatas untuk tipe data majemuk (compound types), dan hampir tidak menyediakan cara untuk membuat struktur data yang ukurannya bisa berubah-ubah saat program berjalan(runtime).

**PawnPlus** hadir untuk mengatasi keterbatasan ini dengan menyediakan **Dynamic Container** yaitu struktur data fleksibel yang bisa bertambah atau berkurang isinya secara runtime tanpa harus menyesuaikan ukuran berulang kali setiap compile.

Kontainer-kontainer ini bisa menyimpan **nilai dari berbagai jenis tipe data**, karena secara internal menggunakan sistem **variant**. Variant sendiri adalah tipe data serbaguna yang bisa menampung nilai apa pun, seperti integer, float, string, hingga referensi ke kontainer lain.

Jenis-jenis kontainer yang tersedia di PawnPlus antara lain:

* [Variants](Variants)
* [Lists](Lists)
* [Linked lists](Linked-lists)
* [Maps](Maps)
* [Pools](Pools)
* [Iterators](Iterators)

Dengan adanya kontainer ini, kamu bisa membangun logika program yang lebih rapi, efisien, dan fleksibel—tanpa harus repot bikin struktur data dari nol seperti di Pawn biasa.

---