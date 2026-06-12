# Tag system

Di Pawn biasa, tag (`Float:`, `bool:`, `Money:`) itu cuma alat **compile-time** untuk memberi makna pada nilai. Saat runtime, tag hilang, semua jadi cell mentah. Itulah kenapa kamu tidak bisa, misalnya, menambahkan dua variant float dan berharap PawnPlus tahu harus memakai `floatadd`.

**Tag system** PawnPlus mengangkat tag dari sekadar hint compile-time menjadi sesuatu yang **hidup di runtime**. Anggap ini seperti memberi setiap tag sebuah "buku manual": "kalau ada yang menambahkan nilai bertag ini, lakukan operasi ini; kalau dijadikan string, tampilkan begini".

* [Universal tag (tag_uid)](#universal-tag)
* [Derived tag (subtag)](#derived-tag)
* [Tag operations: operator overloading runtime](#tag-operations)
* [Membuat tag baru](#membuat-tag-baru)
* [Contoh: tipe Complex number](#contoh-tipe-complex)
* [Mengontrol ownership](#mengontrol-ownership)
* [Daftar native penting](#daftar-native-penting)

## Universal tag

Setiap AMX script punya set tag dan ID lokalnya sendiri. Masalahnya, ID lokal ini berbeda antar script. Supaya [dynamic container](Dynamic-containers) bisa "membawa" informasi tag dari satu script ke script lain, PawnPlus memberi setiap tag sebuah **universal identifier** (`tag_uid`) berdasarkan namanya.

```pawn
new tag_uid:uid = tag_uid(tagof(Float:));
assert uid == tag_uid_float;
assert tag_id(uid) == tagof(Float:);   // konversi balik ke ID lokal
```

* `tag_uid(...)` — konversi tag ID lokal ke universal.
* `tag_id(...)` — konversi balik. Mengembalikan 0 kalau tag itu tidak terdefinisi di script saat ini.

Semua fungsi PawnPlus yang menerima tag ID juga menerima tag uid (nilai < 0x80000000 dianggap uid):

```pawn
new Variant:v = var_new(0x3F800000, .tag_id = tag_uid_float);  // setara tagof(Float:)
assert str_val(v) == @("(1.000000)");
```

## Derived tag

PawnPlus bisa menyatakan bahwa sebuah tag "lebih spesifik" dari tag lain. Caranya pakai karakter `@` di nama tag. `A@B@C` adalah **subtag** dari `A@B`, yang subtag dari `A`.

```
  String                <- tag dasar
   └── String@Global  (alias: GlobalString)   <- subtag, "setiap GlobalString juga String"
```

Ini penting untuk mengambil nilai dari container secara aman:

```pawn
new GlobalString:str = @("new str");
new Variant:v = var_new(str);
assert var_tagof(v) == tagof(GlobalString:);

new String:str2;
assert var_get_safe(v, str2);   // BERHASIL: GlobalString adalah subtag dari String
```

Cek hubungan tag dengan `tag_base`.

## Tag operations

Inilah inti tag system: setiap tag punya kumpulan **operations** yang berkaitan dengan operator Pawn yang bisa di-overload. Saat variant melakukan operasi (misalnya `var_add`), PawnPlus mencari operation `add` pada tag nilainya.

Kamu bisa mendaftarkan public function untuk menangani operasi tertentu:

```pawn
forward MyTag_Add(arg1, arg2);
public MyTag_Add(arg1, arg2)
{
    return arg1 * arg2;   // definisi kustom "penjumlahan" untuk MyTag
}

forward String:MyTag_ToString(arg);
public String:MyTag_ToString(arg)
{
    return str_format("[%d]", arg);
}

main()
{
    new MyTag:a = MyTag:2, MyTag:b = MyTag:3;
    new tag_uid:tag = tag_uid(tagof(a));
    tag_set_op(tag, tag_op_add, "MyTag_Add");
    tag_set_op(tag, tag_op_string, "MyTag_ToString");
    tag_lock(tag);

    new MyTag:c = MyTag:tag_call_op(tag, tag_op_add, _:a, _:b);
    print_s(str_val(c));   // [6]
}
```

Daftar operation yang tersedia:

| Operation | Arti | Operand | Return |
|-----------|------|---------|--------|
| `add` `sub` `mul` `div` `mod` | aritmatika biner | 2 | tag |
| `neg` `inc` `dec` | aritmatika uner | 1 | tag |
| `eq` `neq` `lt` `gt` `lte` `gte` | perbandingan | 2 | `bool` |
| `not` | negasi logika | 1 | `bool` |
| `string` | jadi string | 1 | `String` |
| `format` | string terformat | 3 | `String` |
| `delete` | penghapusan | 1 | |
| `release` | release / delete rekursif | 1 | |
| `collect` | GC collection | 1 | |
| `copy` `clone` | salin / deep copy | 1 | tag |
| `assign` `init` | copy assignment / construction | 1 | tag |
| `hash` | nilai hash (untuk key map) | 1 | int |
| `acquire` | naikkan refcount (GC-object) | 1 | |
| `handle` | dapatkan lifetime handle | 1 | `Handle` |

> Set tag bawaan (`Float`, `bool`, dll) **tidak bisa** diubah operasinya, tapi kamu bisa mengubah operasi tag lain (termasuk derived tag).

## Membuat tag baru

`tag_new` membuat tag yang benar-benar baru, tidak terikat script mana pun, cukup dengan nama:

```pawn
new tag_uid:tag = tag_new("Complex", tag_uid_list);
print_s(tag_name_s(tag));   // List@Complex+95174200 (nama unik di-generate)
```

Karena variant operations bekerja pada cell (bukan array), tipe kompleks yang butuh banyak nilai harus pakai [List](Lists) atau variant lain sebagai basis. Mewarisi dari `List` otomatis membuat `delete_deep` menghapus list di dalamnya.

## Contoh: tipe Complex

Ini contoh nyata membuat tipe bilangan kompleks (complex number) sebagai tag dinamis. Tiap bilangan kompleks disimpan sebagai list 2 elemen `[real, imaginary]`:

```pawn
forward List:Complex_Add(List:arg1, List:arg2);
public List:Complex_Add(List:arg1, List:arg2)
{
    new Float:a = Float:list_get(arg1, 0), Float:b = Float:list_get(arg1, 1);
    new Float:c = Float:list_get(arg2, 0), Float:d = Float:list_get(arg2, 1);
    return list_new_args(a+c, b+d);
}

forward List:Complex_Mul(List:arg1, List:arg2);
public List:Complex_Mul(List:arg1, List:arg2)
{
    new Float:a = Float:list_get(arg1, 0), Float:b = Float:list_get(arg1, 1);
    new Float:c = Float:list_get(arg2, 0), Float:d = Float:list_get(arg2, 1);
    return list_new_args(a*c - b*d, a*d + b*c);   // (a+bi)(c+di)
}

forward String:Complex_String(List:arg);
public String:Complex_String(List:arg)
{
    new Float:a = Float:list_get(arg, 0), Float:b = Float:list_get(arg, 1);
    return str_format("%f+%fi", a, b);
}

new tag_uid:complex_tag;
main()
{
    complex_tag = tag_new("Complex", tag_uid_list);
    tag_set_op(complex_tag, tag_op_add, #Complex_Add);
    tag_set_op(complex_tag, tag_op_mul, #Complex_Mul);
    tag_set_op(complex_tag, tag_op_string, #Complex_String);
    tag_lock(complex_tag);
}
```

Setelah ini, variant bertag `complex_tag` otomatis memproses operator aritmatika, konversi ke string, dan garbage collection dengan benar.

## Mengontrol ownership

Operation `collect` itu spesial: dipanggil terakhir sebelum variant apa pun dihapus. Mendefinisikannya menandakan container yang menyimpan objek itu **memiliki sepenuhnya** objek tersebut:

```pawn
new List:l = list_new_args(1.0, 1.0);
new Variant:v = var_new(l, tag);   // v "memiliki" l
var_delete(v);
assert !list_valid(l);              // l ikut terhapus
```

Kadang ini tidak diinginkan. Untuk mendapatkan ownership + isolasi penuh, pakai `assign` dan `init` agar nilai selalu disalin saat disimpan ke lokasi baru:

```pawn
tag_set_op(tag, tag_op_assign, "Complex_Copy");
tag_set_op(tag, tag_op_init, "Complex_Copy");

new List:l = list_new_args(1.0, 1.0);
new Variant:v = var_new(l, tag);   // l DISALIN ke v (lewat tag_op_init)
var_delete(v);                      // yang dihapus salinannya
assert list_valid(l);               // l asli tetap aman
```

`tag_op_init` dipanggil saat nilai jadi input; `tag_op_assign` saat nilai diekstrak atau variant disalin.

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Konversi tag | `tag_uid`, `tag_id`, `tag_base`, `tag_name`, `tag_name_s` |
| Membuat tag | `tag_new`, `tag_lock`, `tag_derived` |
| Operations | `tag_set_op`, `tag_get_op`, `tag_call_op` |
| Konstanta uid | `tag_uid_float`, `tag_uid_bool`, `tag_uid_string`, `tag_uid_list`, `tag_uid_variant`, dll |
| Op id | `tag_op_add`, `tag_op_sub`, `tag_op_string`, `tag_op_format`, `tag_op_collect`, dll |

---

Topik terkait: [Variants](Variants), [Handles](Handles), [String formatting](String-formatting), [Garbage collection dan resource management](Garbage-collection-and-resource-management).
