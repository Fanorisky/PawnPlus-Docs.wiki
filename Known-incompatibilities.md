# Known incompatibilities

PawnPlus bekerja dengan cara "menghubungkan diri" (hooking) ke beberapa fungsi internal AMX untuk menyediakan fitur-fiturnya. Sayangnya, beberapa plugin lain juga melakukan hal serupa, sehingga kadang terjadi konflik. Halaman ini mendaftar masalah yang sudah diketahui beserta solusinya.

> **Solusi umum:** sejak versi 1.4.3, sebagian besar sumber konflik bisa dimatikan lewat environment variable:
> * `PAWNPLUS_NO_AMX_HOOKS` = matikan fungsi asynchronous & enhancement terkait AMX.
> * `PAWNPLUS_NO_FILE_HOOKS` = matikan modul debug.
>
> Set ke nilai apa pun selain `0` untuk mengaktifkan.

* [SAMPGDK](#sampgdk)
* [YSI](#ysi)
* [Crashdetect](#crashdetect)
* [Rust SDK (samp-rs)](#rust-sdk)
* [open.mp / pawn-natives](#openmp-pawn-natives)

## SAMPGDK

**Semua public function dilaporkan ada.** SAMPGDK meng-hook `amx_FindPublic` agar selalu melaporkan sukses (mengembalikan index negatif) bahkan untuk public function yang tidak ada. Beberapa native PawnPlus mengandalkan laporan keberadaan public function yang benar, sehingga bisa tidak bekerja sesuai harapan.

PawnPlus akan memunculkan **warning** saat hal ini terjadi.

**Solusi:** gunakan `pp_public_min_index` atau `pp_use_funcidx` untuk menangani masalah ini.

## YSI

**Caching index public function & urutan load.** YSI tampaknya menata ulang tabel public function saat startup, mengubah index dan nama yang berkaitan. Kalau `pawn_register_callback` dipanggil **sebelum** ini terjadi, dia mengingat index awal, sehingga callback yang salah ikut terpanggil.

**Solusi:** pastikan registrasi callback dilakukan setelah YSI selesai menata ulang tabelnya.

## Crashdetect

Versi 4.20 dan 4.21 Crashdetect mengubah kode yang berkaitan dengan hooking fungsi C `fopen`, menyebabkan crash dalam situasi tertentu.

**Solusi:** matikan hook `fopen` dengan men-set `PAWNPLUS_NO_FILE_HOOKS=1`.

## Rust SDK

Plugin yang memakai [samp-rs](https://github.com/Pycckue-Bnepeg/samp-rs) **tidak** berinteroperasi dengan benar terhadap dynamic string atau variant PawnPlus, karena SDK-nya tidak menghormati AMX API saat membaca argumen native, sehingga tidak bisa membaca memori di luar range AMX.

**Solusi:** tidak ada workaround langsung. Hindari mengoper dynamic string/variant PawnPlus ke native dari plugin berbasis samp-rs.

## open.mp / pawn-natives

**Crash terkait subhook saat native hook.** Native function di open.mp dikompilasi memakai stub yang membungkus native asli. Pada Linux, kode stub ini kadang dioptimasi dengan cara yang membuat subhook salah menafsirkannya, menghasilkan trampoline tidak valid dan segmentation fault.

**Solusi:** gunakan mekanisme hooking berbeda lewat `pp_native_hook_recursive(false)`.

---

> Kalau kamu mengalami crash atau perilaku aneh saat memakai PawnPlus bersama plugin lain, langkah pertama yang baik adalah mencoba mematikan hook lewat `PAWNPLUS_NO_AMX_HOOKS` dan/atau `PAWNPLUS_NO_FILE_HOOKS` untuk mengisolasi sumber masalah.

Topik terkait: [AMX](AMX), [Tasks](Tasks).
