# Strings

String di Pawn biasa itu sederhana tapi merepotkan. Kamu harus selalu mendeklarasikan ukuran array di awal: `new text[128];`. Kekecilan? Kepotong. Kegedean? Buang-buang memori. Mau menggabung dua string panjang? Harus hitung-hitung buffer sendiri.

**Dynamic string** PawnPlus menyelesaikan ini. Anggap string biasa itu seperti **gelas berukuran tetap**, sedangkan dynamic string itu seperti **balon**: dia mengembang dan mengempis sesuai isi, dan kamu cukup memegang "tali"-nya (pointer) tanpa peduli ukuran sebenarnya.

Dynamic string adalah string yang dialokasikan secara dinamis dan bersifat **mutable** (bisa diubah). Kamu memanipulasinya lewat alamatnya di memori (pointer), yang di-tag `String` atau `ConstString`.

```
  Pawn biasa:              Dynamic string:
  new text[128];           new String:s = @("halo");
  +---+---+---+---+...      +-------+        +-----------------+
  | h | a | l | o | (124    | s     | -----> | h | a | l | o | \0 |
  +---+---+---+---+ slot    +-------+        +-----------------+
   ukuran tetap, boros)      "tali"            ukuran pas, otomatis
```

* [Membuat string](#membuat-string)
* [Operator string](#operator-string)
* [String vs ConstString](#string-vs-conststring)
* [Mengambil isi ke buffer](#mengambil-isi-ke-buffer)
* [Interoperabilitas dengan native](#interoperabilitas-dengan-native)
* [Null string](#null-string)
* [Lifetime dan garbage collection](#lifetime-dan-garbage-collection)
* [Daftar native penting](#daftar-native-penting)

## Membuat string

Cara paling umum: pakai `@` (alias dari `str_new_static`) pada literal string:

```pawn
new String:str = @("Dynamic string");
```

Ada beberapa cara membuat string sesuai kebutuhan:

```pawn
new String:a = @("teks");              // dari literal (paling cepat)
new String:b = str_new("teks");        // dari array biasa
new String:c = str_new_buf(64);        // buffer kosong ukuran 63 + null
new String:d = str_format("%d-%s", 5, "x"); // dengan formatting
```

> Perbedaan `@`/`str_new_static` dan `str_new`: `str_new_static` membawa panjang string sehingga tidak perlu dihitung ulang (boleh mengandung null character di tengah). Pakai `str_new` kalau stringmu lebih pendek dari array yang menampungnya.

## Operator string

Untuk kemudahan, ada tiga operator yang didefinisikan untuk dynamic string:

```pawn
new String:a = @("Hello ");
new String:b = @("world!");
new String:c = a + b;          // concatenation (-> str_cat)
assert c == @("Hello world!"); // by-value equality (-> str_eq)
```

* `+` = concatenation (digabung)
* `==` = perbandingan **by-value** (membandingkan isi)
* `%` = concatenation juga (dipakai kalau argumen `+` beda tag, karena compiler Pawn suka mengurutkan ulang argumen `+`)

> Jangan pakai operator lain pada string, kemungkinan besar itu kesalahan dan dilarang. Integer dan float bisa otomatis dikonversi ke string kalau dipakai di posisi string, tapi fitur ini harus diaktifkan dengan mendefinisikan `PP_SYNTAX_STRING_OP`.

## String vs ConstString

Karena string selalu mutable, fungsi bisa mengubah isinya. Untuk menandai fungsi yang **tidak** mengubah string, pakai tag `ConstString` (mirip seperti kamu memakai `const` pada array biasa).

```pawn
// Fungsi ini TIDAK mengubah input, buat string BARU:
stock String:GetHalf(ConstStringTag:str)
{
    return str_sub(str, 0, str_len(str)/2);
}

// Fungsi ini MENGUBAH input, kembalikan instance YANG SAMA:
stock String:MakeHalf(StringTag:str)
{
    return str_del(str, str_len(str)/2);
}
```

Perhatikan bedanya antara **identitas** (by-reference) dan **kesamaan nilai** (by-value):

```pawn
new String:str1 = @("Hello");
new String:str2 = GetHalf(str1);   // buat instance BARU
assert str1 == @("Hello");         // by-value: str1 tidak berubah
assert str2 == @("He");

new String:str3 = MakeHalf(str1);  // memodifikasi str1
assert _:str1 == _:str3;           // by-reference: str1 dan str3 instance SAMA
assert str3 == @("He");
```

## Mengambil isi ke buffer

Salin isi string kembali ke array biasa dengan `str_get`:

```pawn
new String:str = @("Dynamic string");
new buffer[16];
str_get(str, buffer);
print(buffer);
```

## Interoperabilitas dengan native

Ini fitur yang sangat berguna: hampir semua native function bisa kamu "ubah" supaya menerima dynamic string langsung, tanpa menyalin karakter dulu.

Contoh dengan `print`:

```pawn
native print(const string[]);
native print_s(ConstAmxString:string) = print;  // versi yang terima dynamic string
```

> Tag-nya **harus** `AmxString` atau `ConstAmxString` (bukan `String`), karena alamatnya harus relatif terhadap memori abstract machine. Sintaks `=` membuat alias native dengan nama berbeda tapi merujuk fungsi yang sama. PawnPlus sudah menyediakan `print_s` secara bawaan.

```pawn
new String:str1 = @("Hello ");
new String:str2 = @("world!");
print_s(str1 + str2);
```

Untuk fungsi yang **menulis** ke buffer (output), seperti `GetPlayerName`, gunakan tag `AmxStringBuffer`:

```pawn
native GetPlayerNameStrImpl(playerid, AmxStringBuffer:name, len) = GetPlayerName;
stock String:GetPlayerNameStr(playerid)
{
    new String:str = str_new_buf(MAX_PLAYER_NAME);
    str_resize(str, GetPlayerNameStrImpl(playerid, str, MAX_PLAYER_NAME));
    return str;
}
```

> Fungsi variadic seperti `printf` **tidak bisa** diubah dengan cara ini karena tidak memakai AMX API standar untuk mengakses parameternya. Untuk fungsi variadic lain, konversi ke `AmxString` harus dilakukan manual lewat `str_addr`.

## Null string

Ada nilai string spesial, `STRING_NULL`, yaitu string immutable yang selalu kosong dan tidak bisa dimodifikasi. Berguna sebagai "string kosong" default. Saat di-passing ke fungsi variadic yang biasanya crash kalau diberi string kosong, `STRING_NULL` otomatis dikonversi jadi `"\1;"` supaya aman.

## Lifetime dan garbage collection

Dynamic string memakai mekanisme mirip garbage collection. String yang baru dibuat hidup **sementara**, kecuali kamu "miliki" dengan `str_acquire`, lalu lepaskan dengan `str_release`:

```pawn
new String:s = str_acquire(@("simpan ini"));
// ... pakai lama ...
str_release(s);
```

Karena plugin tidak bisa memindai memori untuk tahu apakah sebuah string masih dipakai, dia butuh "petunjuk" lewat pasangan `str_acquire`/`str_release`. Detail di halaman [Garbage collection dan resource management](Garbage-collection-and-resource-management).

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat | `str_new`, `str_new_static` (`@`), `str_new_arr`, `str_new_buf`, `str_format`, `str_val`, `str_clone` |
| Info | `str_len`, `str_size`, `str_getc`, `str_cmp`, `str_eq`, `str_empty`, `str_valid` |
| Manipulasi | `str_cat`, `str_sub`, `str_del`, `str_ins`, `str_setc`, `str_resize`, `str_clear`, `str_format` |
| Pencarian | `str_find`, `str_replace`, `str_split`, `str_join` |
| Transformasi | `str_to_lower`, `str_to_upper`, `str_set` |
| Ambil isi | `str_get`, `str_addr`, `str_addr_const`, `str_buf_addr` |
| Lifetime | `str_acquire`, `str_release`, `str_delete`, `str_valid` |

---

Topik terkait: [Variants](Variants), [String formatting](String-formatting), [Lists](Lists), [Maps](Maps).
