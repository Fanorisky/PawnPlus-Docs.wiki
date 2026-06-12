Ini adalah dokumentasi PawnPlus berbahasa Indonesia yang ditulis ulang agar lebih lengkap, lebih banyak contoh, dan lebih mudah dipahami dibanding wiki resminya. Tutorial di sini mengasumsikan `PP_SYNTAX` sudah didefinisikan untuk mengaktifkan fitur sintaks tambahan.

> Dokumentasi ini masih terus dikembangkan. Halaman akan bertambah seiring waktu.

## Daftar Isi

### Dynamic containers
Struktur data fleksibel yang ukurannya bisa berubah-ubah saat runtime:

* [Dynamic containers](Dynamic-containers) — pengantar & alasan kenapa butuh kontainer dinamis
   * [Variants](Variants) — "kotak ajaib" yang menyimpan nilai + tag-nya; fondasi semua kontainer
   * [Lists](Lists) — array dinamis (`std::vector`), akses by index cepat
   * [Linked lists](Linked-lists) — sisip/hapus di tengah super cepat
   * [Maps](Maps) — pasangan key-value, seperti kamus
   * [Pools](Pools) — slot ber-index stabil, pengganti `data[MAX][enum]`
   * [Iterators](Iterators) — cara seragam menelusuri semua kontainer

## Tentang PawnPlus

PawnPlus adalah plugin yang memperluas kemampuan bahasa Pawn dengan tipe data dan teknik yang tidak tersedia secara bawaan, seperti struktur data dinamis, string dinamis, variant, task asinkron, expression, dan banyak lagi.

Untuk daftar lengkap semua fungsi yang bisa dipakai, lihat file [include `PawnPlus.inc`](https://github.com/IllidanS4/PawnPlus/blob/master/pawno/include/PawnPlus.inc).