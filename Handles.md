# Handles

Kamu sudah tahu bahwa [List](Lists), [Map](Maps), dan [Pool](Pools) harus dihapus manual dengan `list_delete`, `map_delete`, dll. Masalahnya: gampang lupa, dan kalau kode-nya error di tengah jalan sebelum sempat `delete`, terjadilah **memory leak**.

**Handle** adalah solusinya. Anggap Handle itu seperti **penitipan otomatis dengan timer**: kamu titipkan objek, dan begitu tidak ada lagi yang memegang tiketnya, objek itu otomatis dibersihkan. Kamu tidak perlu repot mengingat untuk "mengambil" lagi.

Secara teknis, Handle adalah `shared_ptr`-nya PawnPlus. Objek apa pun bisa dibungkus dalam handle, dan handle itu yang mengurus lifetime-nya. Begitu garbage collector menganggap handle bisa dibuang, objek di dalamnya ikut dihapus otomatis.

```
       Handle h                  garbage collector
      +---------+                jalan saat script pause
      | [tiket] | ----> [ List l ]
      +---------+                    |
       saat h dibuang GC,            v
       l ikut terhapus otomatis   list_delete(l) dipanggil sendiri
```

* [Penggunaan dasar](#penggunaan-dasar)
* [Mengontrol lifetime](#mengontrol-lifetime)
* [Kasus nyata: binding task ke pemain](#kasus-nyata-binding-task)
* [Weak handle](#weak-handle)
* [Generic handle](#generic-handle)
* [Daftar native penting](#daftar-native-penting)

## Penggunaan dasar

Handle dibuat dengan `handle_new`, mirip cara membuat [variant](Variants):

```pawn
new List:l = list_new();
new Handle:h = handle_new(l);
```

Saat handle dibuat, dia memanggil `acquire` pada objek. Saat handle dihapus dengan cara apa pun, dia memanggil `release` atau `delete_deep` pada objek tersebut.

```pawn
new List:l = list_new();
new Handle:h = handle_new(l);
wait_ms(1);                  // script pause -> GC jalan
assert !list_valid(l);       // list sudah otomatis terhapus!
```

Di sini list dilindungi handle. Begitu kode di-pause, handle masih ada di local pool, lalu GC menghapus handle dan akibatnya list ikut terhapus.

## Mengontrol lifetime

Untuk menjaga objek tetap hidup, pakai pasangan `handle_acquire` dan `handle_release` yang menaikkan reference count sementara:

```pawn
new List:l = list_new();
new Handle:h = handle_new(l);
handle_acquire(h);           // lindungi
wait_ms(1);
handle_release(h);           // lepas
assert list_valid(l);        // masih hidup karena tadi dilindungi
wait_ms(1);
assert !list_valid(l);       // sekarang baru terhapus
```

Cara yang lebih ringkas dan **lebih aman**: `pawn_guard`. Ini melindungi objek selama durasi context (fungsi) saat ini, dan tetap aman walau terjadi error:

```pawn
public Task(Handle:h)
{
    new List:l;
    if(!handle_get_safe(h, l)) return;
    pawn_guard(h);           // l dijamin hidup sampai fungsi selesai

    task_await(...);         // operasi async yang mem-pause fungsi
    assert list_valid(l);    // l pasti masih ada di sini
}
```

> Inilah cara yang disarankan untuk berbagi objek. Karena kalau terjadi error, `delete` eksplisit tidak akan terpanggil, tapi `pawn_guard` tetap membersihkan dengan benar.

## Kasus nyata: binding task

Bayangkan kamu punya task yang harus dibatalkan saat pemain disconnect. Pendekatan naif pakai `task_delete` berbahaya, karena ID task bisa saja sudah dipakai ulang oleh task lain yang tidak berhubungan:

```pawn
new Task:t = task_ms(1000);
amx_forked()
{
    wait_ms(500 + random(1000));  // simulasi disconnect
    print("Cancelling");
    task_delete(t);               // BAHAYA: ID t mungkin sudah dipakai task lain
}
task_await(t);
```

Handle menyelesaikan ini, karena dia melacak objek **berdasarkan identitas sebenarnya**, bukan cuma ID:

```pawn
new Handle:h = handle_new(t);
handle_acquire(h);
wait_ms(500 + random(1000));
print("Cancelling");
handle_release(h);                // aman, hanya menghapus task yang benar
```

`handle_linked` bisa dipakai untuk mengecek apakah objek yang dilacak masih hidup. List, linked list, map, dan task bekerja sama secara khusus dengan handle lewat "lifetime monitor object".

## Weak handle

Kadang sebuah objek perlu hidup lebih lama daripada handle-nya. Untuk itu pakai **weak handle**: dia tidak otomatis menghapus objek saat dibuang, tapi tetap bisa melacak lifetime-nya.

```pawn
new List:l = list_new();
new Handle:h = handle_new(l, .weak = true);
handle_delete(h);
assert list_valid(l);        // l TIDAK ikut terhapus (weak)
```

```pawn
new List:l = list_new();
new Handle:h = handle_new(l, .weak = true);
assert handle_linked(h);     // masih terhubung
list_delete(l);
assert !handle_linked(h);    // l dihapus -> handle tahu objeknya mati
```

Bedanya:

| | Handle biasa (strong) | Weak handle |
|--|--|--|
| Menghapus objek saat dibuang? | Ya | Tidak |
| Bisa melacak lifetime? | Ya | Ya |
| Untuk apa | kepemilikan & cleanup otomatis | sekadar "mengintip" tanpa memiliki |

## Generic handle

Handle bisa generic, mirip iterator, agar tipe objeknya terjaga saat compile:

```pawn
public Task(Handle<List>:h)
{
    new List:l = handle_get<List>(h);
    pawn_guard(h);

    task_await(...);
    assert list_valid(l);
}
```

Contoh keren: melindungi resource user-defined tag, misalnya file handle agar selalu ditutup:

```pawn
forward File_release(File:arg);
public File_release(File:arg)
{
    fclose(arg);
}

main()
{
    tag_set_op(tag_uid(tagof(File:)), tag_op_release, #File_release);
}

stock NewFile()
{
    new File:f = ftemp();
    new Handle<File>:h = handle_new<File>(f);
    // h boleh di-pass ke mana saja, bahkan di-return,
    // file dijamin akan ditutup pada akhirnya
}
```

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat/hapus | `handle_new`, `handle_delete`, `handle_valid`, `handle_clone` |
| Ambil isi | `handle_get`, `handle_get_safe`, `handle_alive`, `handle_linked` |
| Lifetime | `handle_acquire`, `handle_release`, `pawn_guard` |
| Konstanta | `HANDLE_NULL`, `INVALID_HANDLE` |

---

Topik terkait: [Garbage collection dan resource management](Garbage-collection-and-resource-management), [Tasks](Tasks), [Variants](Variants), [Tag system](Tag-system).
