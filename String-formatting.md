# String formatting

Kamu pasti sudah kenal `format` dan `printf` di Pawn dengan specifier `%d`, `%s`, `%f`. PawnPlus membawa formatting ini ke level yang jauh lebih kuat lewat [dynamic string](Strings), dengan dua keuntungan utama: **sintaks baru berbasis kurung kurawal** dan **lebih banyak specifier + opsi**.

Fungsi utamanya: `str_format` (mirip `format`) dan `str_val` (untuk satu nilai tunggal).

```
  str_format("HP: {0:d} / Pos: {1:.2f}", hp, posX)
                    |          |
                    |          +-- argumen index 1, float 2 desimal
                    +------------- argumen index 0, integer
```

* [Dua gaya sintaks: brace vs percent](#dua-gaya-sintaks)
* [str_val untuk nilai tunggal](#str-val)
* [Daftar format selector](#daftar-format-selector)
* [Embedding expression](#embedding-expression)
* [Locale (bahasa & encoding)](#locale)
* [Custom format specifier](#custom-format-specifier)
* [Daftar native penting](#daftar-native-penting)

## Dua gaya sintaks

**Brace syntax** (baru, disarankan). Format item ditulis `{index:format}`:

```pawn
str_format("{0:d} dan {1:f}", 152, 8.63);   // "152 dan 8.630000"
```

* `{` diikuti index argumen (mulai 0), lalu `:`, lalu format string.
* Karakter terakhir adalah **format selector** (huruf yang menentukan tipe).
* Kurung kurawal biasa di-escape dengan `%{` dan `%}`.
* Color code valid seperti `{FF8000}` dibiarkan apa adanya (tidak dianggap format item).

```pawn
str_format("{FFFFFF} %{{0:d}%}", 152);   // "{FFFFFF} {152}"
```

**Percent syntax** (kompatibel gaya lama). `%` diikuti opsi lalu huruf selector:

```pawn
str_format("%d dan %f", 152, 8.63);   // sama seperti contoh brace di atas
```

Untuk argumen posisional di gaya percent, pakai `%index$`: `%0$d` artinya argumen index 0. `%%` menghasilkan karakter `%` literal.

> Token spesial `^` berarti "index argumen otomatis bertambah". `{^:d} {^:f} {^:s}` setara dengan `%d %f %s`.

## str_val

`str_val` memformat satu nilai tunggal tanpa sintaks tambahan. `str_val(x, .format="f")` kira-kira setara `str_format("{0:f}", x)`, tapi tag dari `x` sudah diketahui:

```pawn
new String:s = str_val(3.14159, .format = ".2f");   // "3.14"
print_s(str_val(myList));                            // representasi string list
```

Ini sangat berguna untuk mengubah container/variant apa pun jadi string saat debugging.

## Daftar format selector

| Huruf | Format | Arti | Contoh |
|-------|--------|------|--------|
| `i` | `[Cwidth][.precision]` | integer desimal bertanda. Padding `C`, lebar `width`. `precision` jadikan fixed-point | ` 8d` -> pad jadi 8 char; `.2d` jadikan `1234` -> `12.34` |
| `u` | `[Cwidth][.precision]` | integer desimal tak bertanda | |
| `h`/`x` | `[Cwidth]` | integer heksadesimal | |
| `o` | `[Cwidth]` | integer oktal | |
| `f` | `[Cwidth][.precision]` | bilangan float | `.3f` -> `1.0` jadi `1.000` |
| `d` | `[Cwidth][.precision]` | seperti `i`, tapi bisa jadi `u`/`f` kalau tag diketahui | |
| `c` | `[count]` | satu karakter, opsional diulang | `3c` -> `'A'` jadi `AAA` |
| `b` | `[01[.width]]` | bitset, pakai char `0` dan `1` | `AB.8b` -> `7` jadi `AAAABBBB` |
| `m` | `[$][Cwidth][.precision]` | nilai moneter sesuai locale, dengan simbol mata uang | `$m` -> `$12.34` |
| `t` | `format[+hours[:minutes]]` | Unix timestamp jadi waktu sesuai locale | |
| `s` | `[Cwidth][.size]` | string biasa, padding `C`, max `size` | `.144s` -> potong ke panjang chat line |
| `S` | `[Cwidth][.size]` | dynamic string PawnPlus | |
| `q`/`e` | `[C[chars]]` | string ter-escape, `C` karakter escape | escape `\`, `'` |
| `Q`/`E` | `[C[chars]]` | dynamic string ter-escape | |
| `v` | | nilai dengan tipe tak ditentukan | |
| `V` | `options` | sebuah [variant](Variants); selector dalam dipilih otomatis | `.3V` untuk `var_new(1.0)` jadi `1.000` |
| `P` | `options` | hasil `pawn_arg_pack`, seperti `V` | |

> **Padding character (`C`)**: huruf/karakter sebelum `width` menentukan karakter pengisi. Contoh `08d` mengisi dengan nol: `42` jadi `00000042`. ` 8d` (spasi) mengisi dengan spasi.

## Embedding expression

Kurung kurawal juga bisa membungkus [expression](Expressions) yang akan di-parse dan dieksekusi (seperti `expr_parse`):

```pawn
str_format("Hasil: {$arg0 + $arg1}", 10, 5);   // "Hasil: 15"
```

Kalau diikuti `:`, hasilnya diformat seperti selector `V`. Ini membuat format string jadi sangat ekspresif.

## Locale

Kamu bisa mengatur locale/encoding di tengah format string pakai `{$enc:identifier}`:

```pawn
str_format("{$enc:en-US}{0:m}", 1234);   // "USD12.34" (format mata uang en-US)
str_format("{$enc:}{0:f}", 3.14);        // {$enc:} reset locale ke default global
```

Efek locale: angka diformat sesuai aturan lokal (pemisah ribuan, titik desimal), string dikonversi encoding, mata uang dan waktu mengikuti aturan lokal. Detail di halaman [Configuring the locale](Configuring-the-locale-for-language-and-encoding‐aware-operations).

## Custom format specifier

Ini fitur lanjutan yang powerful. Kamu bisa mendaftarkan selector baru yang terhubung ke sebuah tag. Contoh klasik: bikin `%p` yang otomatis menampilkan nama pemain dari player ID.

```pawn
forward String:PlayerNameFormat(playerid, type, String:format);
public String:PlayerNameFormat(playerid, type, String:format)
{
    if(!IsPlayerConnected(playerid)) return STRING_NULL;
    new name[MAX_PLAYER_NAME+1];
    GetPlayerName(playerid, name, sizeof name);
    return str_new(name);
}

new tag_uid:uid = tag_new("PlayerName");
tag_set_op(uid, tag_op_format, "PlayerNameFormat");   // lihat halaman Tag system
tag_lock(uid);
str_register_format('p', uid);   // daftarkan selector 'p'

str_format("%p sedang online", 0);   // -> "<nama pemain id 0> sedang online"
```

Mekanismenya menggunakan [tag operations](Tag-system#tag-operations): selector terhubung ke tag, dan operation `format`/`string` dari tag itu yang menghasilkan stringnya.

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Format | `str_format`, `str_format_s`, `str_val`, `str_cat` |
| Register selector | `str_register_format` |
| Locale | `pp_locale`, `str_convert` |
| Terkait tag | `tag_set_op` (`tag_op_format`, `tag_op_string`) |

---

Topik terkait: [Strings](Strings), [Expressions](Expressions), [Tag system](Tag-system), [Variants](Variants).
