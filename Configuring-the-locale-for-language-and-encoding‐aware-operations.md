# Configuring the locale for language and encoding-aware operations

Pernah perlu memformat angka jadi `1.234.567` (gaya Eropa) bukan `1,234,567`? Atau mengubah teks ke huruf besar dengan benar untuk karakter beraksen? Atau mengonversi string antar encoding (UTF-8, ANSI)? Semua ini butuh konsep **locale**.

Locale adalah "pengaturan budaya" sistem: bahasa, format angka, mata uang, tanggal, dan encoding karakter. PawnPlus memanfaatkan `std::locale` C++ untuk operasi formatting, konversi, dan perbandingan karakter yang sadar-budaya.

> **Penting:** saat di-load, PawnPlus men-set global locale ke **invariant locale** (`"C"`/`"POSIX"`), jadi locale apa pun yang sebelumnya di-set server/environment akan diabaikan. Kamu mengubahnya lewat `pp_locale`.

* [Category locale](#category-locale)
* [Format identifier locale](#format-identifier-locale)
* [Encoding](#encoding)
* [Menentukan nama locale (Windows vs Linux)](#menentukan-nama-locale)
* [Daftar native penting](#daftar-native-penting)

## Category locale

Locale bisa diterapkan per **category**, masing-masing memengaruhi area berbeda:

| Category | Memengaruhi |
|----------|-------------|
| `locale_collate` | kesetaraan & urutan karakter; regex saat `regex_collate`, `str_collation_key` |
| `locale_ctype` | kategori karakter (huruf/digit) & konversi besar-kecil; `str_to_lower`/`str_to_upper`, regex `\d`/`regex_icase` |
| `locale_numeric` | format angka (titik desimal `.` vs `,`); `str_format` dan turunannya |
| `locale_monetary` | selector format `m` (mata uang) |
| `locale_time` | selector format `t` (waktu) |
| `locale_all` | semua category |

> Untuk membuat script sadar-encoding, cukup `locale_ctype` yang diperlukan.

## Format identifier locale

Fungsi yang menerima locale/encoding memakai format terpadu:

```
  encoding+locale name;parameters;…|…
```

Identifier terdiri dari **alternatif** yang dipisah `|`, dicoba berurutan sampai ada *locale name* yang valid di sistem. Komponen mana pun boleh dihilangkan.

Contoh penting (karena nama locale beda antara Windows & Linux, biasanya pakai minimal dua alternatif):

```pawn
pp_locale(locale_all, "cs_CZ.cp1250|cs-CZ");
// coba "cs_CZ.cp1250" (gaya Linux) dulu; kalau gagal, "cs-CZ" (gaya Windows)
```

## Encoding

Bagian *encoding* (sebelum `+`) bisa salah satu:

| Encoding | Arti |
|----------|------|
| `ansi` (default) | character set 8-bit sesuai locale (kode 0-255), boleh multi-byte |
| `unicode` | wide character set; setara `utf16` di Windows, `utf32` di Linux |
| `utf8` | UTF-8; karakter 0-127 langsung, lebih tinggi dipecah ke beberapa cell |
| `utf16` | UCS-2/UTF-16 (0-0xFFFF) |
| `utf32` | UTF-32 (0-0x10FFFF) |

> "Encoding" di sini merujuk representasi sebagai **cell**, bukan byte. Jadi satu karakter UTF-32 tetap satu cell, bukan empat.

Beberapa *parameters* berguna (dipisah `;`):

* `trunc` — perlakukan cell di luar range encoding dengan memotongnya ke ukuran code unit (mis. `0x8800 | 'A'` dikenali sebagai huruf).
* `ucs` — perlakukan surrogate pair UTF-16 sebagai karakter biasa.
* `bom` — kenali/hasilkan byte order mark saat konversi Unicode.
* `fallback=X` — karakter pengganti saat konversi gagal (default `?`).

> Hanya `trunc` dan `ucs` yang bisa di-set global lewat `pp_locale`. Sisanya harus ditentukan eksplisit saat tiap konversi.

## Menentukan nama locale

Nama locale bersifat **spesifik sistem**. Nilainya bisa: `""` (default), `"C"` (invariant), `"*"` (locale sistem), atau nama locale dari sistem.

**Windows** memakai format seperti language tag (`cs-CZ`) atau `language_country.codepage` (`Czech_Czech Republic.1250`). Bisa juga sekadar code page: `.1250`.

**Linux** memakai format seperti `cs_CZ.CP1250`. Set locale yang tersedia bisa diperluas dengan `localedef`:

```bash
# membuat locale baru dengan encoding Windows-1250
localedef -i cs_CZ -f CP1250 cs_CZ.CP1250
# daftar locale tersedia:
locale -a
```

Karena perbedaan ini, **selalu sediakan minimal dua nama** dalam bentuk `locale_linux|locale_windows` kalau scriptmu jalan di kedua platform.

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Set/baca locale | `pp_locale`, `pp_locale_name` |
| Konversi | `str_convert`, `str_set_convert` |
| Case (sadar-locale) | `str_to_lower`, `str_to_upper`, `str_set_to_lower`, `str_set_to_upper` |
| Collation | `str_collation_key`, `str_set_collation_key` |
| Category | `locale_collate`, `locale_ctype`, `locale_numeric`, `locale_monetary`, `locale_time`, `locale_all` |

---

Topik terkait: [String formatting](String-formatting), [Regular expressions](Regular-expressions), [Strings](Strings).
