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

### Strings
* [Strings](Strings) — string dinamis yang ukurannya otomatis menyesuaikan isi
* [String formatting](String-formatting) — formatting canggih dengan brace syntax & banyak selector

### Asynchronous & event
* [Tasks](Tasks) — `await` non-blocking, ubah event-based jadi alur yang rapi
* [Threading](Threading) — jalankan kode berat paralel tanpa freeze server

### Regex
* [Regular expressions](Regular-expressions) — kenali, ambil, & ganti teks berpola

### Lanjutan
* [Expressions](Expressions) — "resep operasi" yang bisa dibangun & dieksekusi saat runtime
* [Handles](Handles) — `shared_ptr` PawnPlus, cleanup objek otomatis
* [Tag system](Tag-system) — angkat tag jadi runtime, operator overloading & tipe kustom
* [AMX](AMX) — virtual machine, context, komunikasi antar-script, & forking
* [Garbage collection dan resource management](Garbage-collection-and-resource-management) — cara GC bekerja & mengelola lifetime objek

### Tutorial & catatan
* [General tips and recommendations](General-tips-and-recommendations) — kebiasaan baik & pola penamaan native
* [Initializers and finalizers](Initializers-and-finalizers) — kode otomatis saat script load/unload
* [Configuring the locale](Configuring-the-locale-for-language-and-encoding‐aware-operations) — pengaturan bahasa & encoding
* [Known incompatibilities](Known-incompatibilities) — konflik dengan plugin lain & solusinya

## Tentang PawnPlus

PawnPlus adalah plugin yang memperluas kemampuan bahasa Pawn dengan tipe data dan teknik yang tidak tersedia secara bawaan, seperti struktur data dinamis, string dinamis, variant, task asinkron, expression, dan banyak lagi.

Untuk daftar lengkap semua fungsi yang bisa dipakai, lihat file [include `PawnPlus.inc`](https://github.com/IllidanS4/PawnPlus/blob/master/pawno/include/PawnPlus.inc).