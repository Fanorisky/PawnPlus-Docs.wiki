# Maps

[List](Lists) menyimpan nilai berdasarkan **posisi** (index 0, 1, 2, ...). Tapi sering kali kita butuh menyimpan nilai berdasarkan **label/kunci** yang kita tentukan sendiri. Misalnya: "berapa uang pemain dengan nama `Andi`?", atau "apa warna kendaraan dengan ID `505`?".

Di sinilah **Map** berperan. Anggap Map itu seperti **kamus**: kamu cari sebuah kata (key), dan langsung dapat artinya (value). Kamu tidak perlu membaca kamus dari halaman pertama, langsung loncat ke kata yang dicari.

Map menyimpan daftar pasangan **key-value**, dengan semua key unik. Secara internal menggunakan `std::unordered_map` (default) atau `std::map` (kalau ordered). Map dioptimalkan untuk akses cepat: berikan key, dapatkan value-nya dengan cepat.

```
      key            value
  +----------+    +---------+
  | "Andi"   | -> | 50000   |   map_get(m, "Andi") -> 50000
  +----------+    +---------+
  | "Budi"   | -> | 12000   |
  +----------+    +---------+
  | 505      | -> | RED     |   key & value boleh tipe apa saja
  +----------+    +---------+
   ^ semua key unik
```

* [Membuat dan menghapus map](#membuat-dan-menghapus-map)
* [Konvensi penamaan native](#konvensi-penamaan-native)
* [Menambah: add vs set](#menambah-add-vs-set)
* [Mengambil value](#mengambil-value)
* [Mengecek dan menghapus key](#mengecek-dan-menghapus-key)
* [Key bertipe string atau referensi](#key-bertipe-string-atau-referensi)
* [Iterasi](#iterasi)
* [Ordered map](#ordered-map)
* [Lifetime](#lifetime)
* [Generic map](#generic-map)
* [Daftar native penting](#daftar-native-penting)

## Membuat dan menghapus map

```pawn
new Map:m = map_new();
// ... pakai ...
map_delete(m);   // wajib!
```

## Konvensi penamaan native

Map punya **banyak** native, tapi jangan panik. Polanya sangat konsisten:

```
map_<TIPE_KEY>_<AKSI>_<TIPE_VALUE>
```

* Kata **sebelum** aksi (`add`/`set`/`get`) menentukan **tipe key**.
* Kata **sesudah** aksi menentukan **tipe value**.
* Tipe bisa: cell (tanpa kata), array (`arr`), string (`str`), atau variant (`var`).

Contoh:

* `map_add(m, key, value)` -> key cell, value cell
* `map_str_add(m, "key", value)` -> key string, value cell
* `map_str_add_arr(m, "key", arr)` -> key string, value array
* `map_var_get_str(m, varKey, out)` -> key variant, value string

Begitu paham polanya, kamu bisa menebak nama native apa pun yang kamu butuhkan.

## Menambah: add vs set

Ada dua keluarga fungsi untuk memasukkan nilai, dan bedanya penting:

* **`map_add`** mencoba menyisipkan pasangan baru. **Gagal** (return `false`) kalau key-nya sudah ada. Cocok untuk memastikan tidak menimpa data lama.
* **`map_set`** menyisipkan pasangan baru, atau **menimpa** value kalau key sudah ada. Cocok untuk "pokoknya nilai ini yang berlaku".

```pawn
new Map:m = map_new();
map_add(m, false, 12);
map_add(m, 0, 13);
map_str_add(m, "key1", 14);
map_str_add_arr(m, "key2", {1, 2, 3});

assert map_get(m, false) == 12;
assert map_get(m, 0) == 13;
assert map_str_get(m, "key1") == 14;

new buffer[16];
assert map_str_get_arr(m, "key2", buffer) == 3;
```

> Perhatikan: tag dari key ikut diperhitungkan saat membandingkan key. `false` (bool) dan `0` (int) dianggap **key yang berbeda** walaupun nilai mentahnya sama, karena tag-nya beda.

## Mengambil value

Sama seperti kontainer lain, ada versi aman dan tidak aman:

```pawn
new val;
if(map_get_safe(m, "key1", val))   // aman: cek dulu key ada & tag cocok
{
    printf("nilai: %d", val);
}

new fast = map_get(m, "key1");     // cepat, tanpa pengecekan
```

Versi yang mengembalikan langsung: `map_get_str_s` (string), `map_get_var` (variant).

## Mengecek dan menghapus key

```pawn
if(map_has_key(m, 0)) { /* ... */ }       // cek keberadaan key cell
if(map_has_str_key(m, "key1")) { /* */ }  // cek key string

map_remove(m, 0);            // hapus pasangan dengan key cell 0
map_str_remove(m, "key1");   // hapus pasangan dengan key string
map_clear(m);                // kosongkan seluruh map
```

## Key bertipe string atau referensi

Karena perbandingan key memakai semantik operator `==` pada variant, tipe referensi (seperti String) dibandingkan **berdasarkan isinya**:

```pawn
new Map:m = map_new();
map_add(m, str_new_static("str1"), 1);
map_add(m, str_new_static("str2"), 2);
assert map_has_key(m, str_new_static("str1"));  // isi string sama -> ketemu
assert map_has_key(m, str_new_static("str2"));
```

Kalau kamu ingin membandingkan **hanya alamat string** (bukan isi), bungkus dengan `pawn_ref<String>`:

```pawn
new Map:m = map_new();
map_add(m, pawn_ref<String>(str_new_static("str1")), 1);
assert !map_has_key(m, pawn_ref<String>(str_new_static("str1")));  // alamat beda
```

Catatan: const string dan non-const string bisa saling cocok sebagai key, karena keduanya memakai subtag dari `String`.

## Iterasi

Map bisa diiterasi seperti list, tapi iterator-nya punya akses ke **key dan value**:

```pawn
new Map:m = map_new();
map_add(m, 1, 5.0);
map_add(m, 1.1, false);
map_add(m, true, 0);

for_map(i : m)
//for(new Iter:i = map_iter(m); iter_inside(i); iter_move_next(i))
{
    new c, Float:f;
    if(iter_get_key_safe(i, c)) printf("%d", c);
    else if(iter_get_key_safe(i, f)) printf("%f", f);
    print("=>");
    if(iter_get_value_safe(i, c)) printf("%d", c);
    else if(iter_get_value_safe(i, f)) printf("%f", f);
}
```

> **Aturan penting:** value dalam sebuah pasangan boleh diubah, tapi **key tidak boleh diubah** karena bisa merusak struktur internal map. Kalau perlu "mengubah key", hapus pasangannya lalu sisipkan pasangan baru.

Untuk loncat langsung ke key tertentu: `map_iter_at`, `map_iter_at_str`, dst.

## Ordered map

Secara default urutan iterasi map **tidak terdefinisi** (acak). Kalau kamu butuh key terurut (ascending), aktifkan ordering:

```pawn
new Map:m = map_new();
map_set_ordered(m, true);   // atau langsung: map_new(true)
map_set(m, 5, 0);
map_set(m, 9, 0);
map_set(m, 7, 0);
map_set(m, -2, 0);
map_set(m, 1, 0);

for_map(it : m)
{
    print_s(str_val(it));   // -2, 1, 5, 7, 9 (terurut)
}
```

`map_set_ordered` mengganti implementasi dari hash map menjadi binary search tree. Operasi lain tetap sama, tapi iterator sekarang bisa berjalan mundur (reverse).

| | Unordered (default) | Ordered |
|--|--|--|
| Implementasi | hash map | binary tree |
| Urutan iterasi | acak | terurut ascending |
| Kecepatan akses | sangat cepat (rata-rata) | sedikit lebih lambat |

## Lifetime

Sama seperti list, map harus dihapus eksplisit:

```pawn
map_delete(m);        // hapus map saja
map_delete_deep(m);   // hapus map + objek yang direferensikan (rekursif)
```

## Generic map

Bisa dibatasi tipe key dan value-nya saat compile (butuh `PP_SYNTAX_GENERIC`). Gunakan `_` untuk tipe yang tidak dibatasi:

```pawn
new Map<_,Float>:m = map_new<_,Float>();
map_add<_,Float>(m, 1, 1.0);
map_add<_,Float>(m, 2, false);   // tag mismatch
map_add<_,Float>(m, 1.0, 6.0);   // tag mismatch (key)
new Float:f = map_get<_,Float>(m, 1);
```

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat/hapus | `map_new`, `map_clone`, `map_delete`, `map_delete_deep`, `map_valid` |
| Menambah (add) | `map_add`, `map_add_arr`, `map_str_add`, `map_str_add_arr`, `map_var_add`, `map_add_map` |
| Set (timpa) | `map_set`, `map_set_arr`, `map_str_set`, `map_var_set`, `map_set_cell` |
| Ambil (get) | `map_get`, `map_get_arr`, `map_get_var`, `map_get_safe`, `map_str_get`, `map_var_get` |
| Cek/hapus key | `map_has_key`, `map_has_str_key`, `map_remove`, `map_str_remove`, `map_remove_if`, `map_clear` |
| Akses by index | `map_key_at`, `map_value_at`, `map_var_key_at`, `map_var_value_at` |
| Ukuran/urutan | `map_size`, `map_capacity`, `map_reserve`, `map_set_ordered`, `map_is_ordered` |
| Cari/hitung | `map_count`, `map_count_if`, `map_tagof`, `map_sizeof` |
| Iterasi | `map_iter`, `map_iter_at`, `map_iter_at_str`, `map_iter_at_var` |

---

Kontainer terkait: [Lists](Lists), [Linked lists](Linked-lists), [Pools](Pools), [Iterators](Iterators), [Variants](Variants).
