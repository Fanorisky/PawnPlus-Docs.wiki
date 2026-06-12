# Regular expressions

Pernah ingin mengecek apakah sebuah teks "berbentuk" tertentu? Misalnya: "apakah nama ini hanya berisi huruf?", "ambil semua angka dari kalimat ini", atau "ganti semua kata kasar dengan `***`". Tanpa regex, kamu harus loop karakter satu per satu yang ribet dan rawan bug.

**Regular expression** (regex) adalah "bahasa mini" untuk mendeskripsikan pola teks. Anggap regex itu seperti **cetakan kue**: kamu definisikan bentuknya sekali, lalu pakai untuk mengenali (match), mengambil (extract), atau mengganti (replace) bagian teks yang cocok.

PawnPlus membungkus fitur regex C++ jadi sekumpulan fungsi yang mudah dipakai.

* [Tiga kegunaan utama](#tiga-kegunaan-utama)
* [Matching: cek pola ada atau tidak](#matching)
* [Extraction: ambil bagian yang cocok](#extraction)
* [Replacement: ganti yang cocok](#replacement)
* [Replacement dengan fungsi](#replacement-dengan-fungsi)
* [Grammar (jenis sintaks regex)](#grammar)
* [Opsi & caching](#opsi-caching)
* [Daftar native penting](#daftar-native-penting)

## Tiga kegunaan utama

```
  Teks: "apple banana orange"
   +------------------------------------------------+
   | MATCH    -> apakah ada kata "apple"?    -> ya  |
   | EXTRACT  -> ambil semua kata            -> [apple, banana, orange] |
   | REPLACE  -> bungkus tiap kata           -> word(apple) word(banana)... |
   +------------------------------------------------+
```

## Matching

`str_match` mengetes apakah string mengandung pola tertentu (occurrence pertama saja, bukan seluruh string):

```pawn
assert str_match(@("apple banana orange"), "\\b(apple|banana)\\b");
```

* `^` dan `$` untuk meng-anchor pola di awal/akhir string.
* Parameter `pos` menentukan offset awal pencarian, dan mengembalikan offset akhir match.

> **Catatan penulisan pattern:** dalam Pawn, backslash di string literal harus ditulis `\\`. Jadi `\b` (word boundary) ditulis `"\\b"`. Alternatifnya pakai dynamic string literal khusus `\"...\"` (string mentah PawnPlus).

## Extraction

`str_extract` mencari pola lalu membuat [List](Lists) baru berisi semua group yang ter-capture, atau `List:0` kalau tidak match. Cocok untuk meng-iterate semua occurrence:

```pawn
new pos = 0;
new String:str = @("apple banana orange");
new List:l;
while((l = str_extract(str, "\\b[[:alpha:]]+\\b", .pos = pos)))
{
    print_s(list_get_str_s(l, 0));   // cetak tiap kata
    list_delete(l);
}
```

Group index 0 selalu seluruh match. Group 1, 2, ... adalah capturing group `(...)`.

## Replacement

`str_replace` mengganti semua occurrence pola dengan string lain. Rujuk capturing group dengan `$1`, `$2` (atau `\1`, `\2`):

```pawn
assert str_replace(@("apple banana orange"), "\\b([[:alpha:]]+)\\b", "word($1)")
    == @("word(apple) word(banana) word(orange)");
```

Untuk mengganti beberapa hal sekaligus dengan pilihan berbeda per pola, pakai `str_replace_list`. Fungsi ini memilih index list sesuai group pertama yang cocok:

```pawn
new List:l = list_new_args_str("($1)", "[$1]");
print_s(str_replace_list(@("(abc)[def]"), "\\[(.*?)\\]|\\((.*?)\\)", l));   // [abc](def)
list_delete(l);
```

## Replacement dengan fungsi

Cara paling powerful: `str_replace_func` memanggil public function untuk tiap occurrence, memberikan semua group beserta panjangnya. Fungsi harus mengembalikan dynamic string.

Contoh nyata, ubah tiap kata jadi kapital di huruf depan:

```pawn
forward String:regex_to_upper(gr1[], gr1_size);
public String:regex_to_upper(gr1[], gr1_size)
{
    return str_to_upper(str_new_arr(gr1, 1)) + str_new(gr1[1]);
}

main()
{
    print_s(str_replace_func(@("apple banana orange"), "\\w+", pawn_nameof(regex_to_upper)));
    // -> "Apple Banana Orange"
}
```

Group pertama (index 0) selalu seluruh match. Di dalam fungsi kamu bisa melakukan operasi kompleks apa pun pada teks.

## Grammar

Jenis sintaks regex bisa diubah lewat opsi:

| Opsi | Grammar |
|------|---------|
| `regex_default` | ECMAScript termodifikasi (default) |
| `regex_basic` | POSIX basic |
| `regex_extended` | POSIX extended |
| `regex_awk` | grammar `awk` |
| `regex_grep` / `regex_egrep` | grammar `grep` / `grep -E` |
| `regex_lex` | Lua patterns (lewat library lex) |

Character class yang didukung grammar default (interpretasinya tergantung locale):

| Ekspresi | Arti |
|----------|------|
| `\d` atau `[:digit:]` | digit apa pun |
| `\w` | huruf, digit, atau `_` |
| `\s` atau `[:space:]` | whitespace |
| `[:alpha:]` | huruf apa pun |
| `[:alnum:]` | huruf atau digit |
| `[:upper:]` / `[:lower:]` | huruf besar / kecil |
| `[:punct:]` | karakter visible non-alfanumerik |
| `[:xdigit:]` | digit heksadesimal |

> Bentuk `[:...:]` harus berada dalam character set eksplisit agar dikenali, misalnya `[[:alpha:]]`.

## Opsi & caching

Semua fungsi regex menerima bit-field `regex_options`. Beberapa yang berguna:

* `regex_icase` — abaikan besar-kecil huruf.
* `regex_percents` — ganti karakter escape dari `\` ke `%`.
* `regex_cached` — simpan objek regex hasil kompilasi di cache (by value), mempercepat pola kompleks yang dipakai berulang.
* `regex_cached_addr` — caching berdasarkan alamat pattern (paling cepat), **hanya** untuk pattern yang tidak berubah lokasinya (mis. `static const` atau literal).

> **Hati-hati caching:** jangan pakai caching untuk pattern yang berubah-ubah tiap kali (misalnya hasil `str_format` dengan angka acak). Cache-nya hampir tidak pernah kena dan malah menumpuk di memori. Untuk pola dari literal string yang konstan, `regex_cached_addr` optimal. Gabungkan dengan `regex_optimize` untuk performa terbaik saat instance dipakai ulang.

Contoh penggunaan caching yang benar:

```pawn
str_match(s, "pattern", .options = regex_cached_addr);          // optimal: alamat literal konstan
str_match(s, str_format("p %d", random(99999)), .options = regex_cached);  // BURUK: pattern beda terus
str_match(s, p);                                                 // pattern berubah? jangan cache sama sekali
```

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Match | `str_match`, `str_match_s` |
| Extract | `str_extract` |
| Replace | `str_replace`, `str_replace_list`, `str_replace_func` |
| Opsi | `regex_default`, `regex_icase`, `regex_cached`, `regex_cached_addr`, `regex_optimize`, `regex_lex` |

---

Topik terkait: [Strings](Strings), [String formatting](String-formatting), [Lists](Lists), [Configuring the locale](Configuring-the-locale-for-language-and-encoding‐aware-operations).
