# AMX

Untuk memahami beberapa fitur paling dalam PawnPlus, kamu perlu sedikit mengenal **AMX** yaitu virtual machine yang menjalankan kode hasil kompilasi Pawn (file `.amx`). Halaman ini agak teknis, tapi konsepnya penting untuk fitur seperti forking dan komunikasi antar-script.

* [Apa itu AMX?](#apa-itu-amx)
* [Layout memori AMX](#layout-memori-amx)
* [Context](#context)
* [Komunikasi antar-AMX](#komunikasi-antar-amx)
* [Forking](#forking)
* [Forking untuk threading](#forking-untuk-threading)
* [Daftar native penting](#daftar-native-penting)

## Apa itu AMX

AMX adalah virtual machine yang mengeksekusi instruksi level rendah hasil kompilasi Pawn. Host application (server SA-MP/open.mp) menjalankan kode AMX lewat salah satu **entry point**: public function, fungsi `main`, atau continuation dari state yang di-pause.

Kode keluar dari entry point dengan dua cara: return normal dari public function, atau menghentikan AMX dengan error code (lewat `#emit halt` atau `amx_yield`).

## Layout memori AMX

Memori AMX terbagi jadi beberapa segmen:

```
  +-----------+  CODE   <- instruksi low-level (operasi, jump, call)
  +-----------+  DATA   <- variabel global & static (hidup seumur program)
  +-----------+  HEAP   <- memori dinamis, reference param, array ke callback
  |    ...    |  (heap tumbuh ke bawah, stack ke atas)
  +-----------+  STACK  <- variabel lokal & argumen fungsi
  +-----------+         (terbagi jadi stack frame per fungsi)
```

* **Code** — instruksi program.
* **Data** — variabel global/static, hidup selama program berjalan.
* **Heap & Stack** — segmen sementara berisi nilai antara. Stack untuk variabel lokal/argumen, heap untuk memori dinamis.

## Context

**Context** adalah state sementara yang dibuat saat sebuah public function dipanggil (mirip stack frame untuk fungsi biasa). Karena instance AMX biasanya permanen, menyimpan informasi di context punya keuntungan: **cleanup otomatis** saat resource yang terikat context perlu dibersihkan.

Fungsi seperti `pawn_guard` memakai context sebagai penyimpanan, sehingga saat context dihapus, guard otomatis melepas resource-nya (lihat [Garbage collection](Garbage-collection-and-resource-management#guards)).

Context disimpan dalam struktur mirip stack per AMX machine, karena native seperti `CallLocalFunction` bisa memanggil public function lain di AMX yang sama secara eksternal. Public function yang dipanggil normal (tanpa native) **tidak** membuat context baru.

## Komunikasi antar-AMX

Saat memakai banyak script, mengoper data antar-script itu sulit. PawnPlus memungkinkan membuat **reference** ke variabel di memori AMX dan mengopernya ke kode di AMX lain.

```pawn
static var = 10;
new Var:ref = amx_var(var);     // buat reference ke variabel
assert amx_valid(ref);
amx_set(ref, 15);               // ubah lewat reference
assert var == 15;
amx_delete(ref);                // wajib dihapus eksplisit
```

* `amx_var` — reference ke satu cell, `amx_var_arr` — ke array.
* Reference menyimpan handle AMX machine + offset memori.
* `amx_valid` mengembalikan false kalau AMX targetnya sudah tidak tersedia.

> Reference ini untuk akses low-level, jadi **tidak** ada pengecekan tag canggih seperti pada variant. Setiap reference wajib dihapus eksplisit dengan `amx_delete`.

## Forking

**AMX forking** adalah cara lanjutan membuat context atau AMX machine baru dari yang sekarang. Bayangkan seperti percabangan jalan: kode "bercabang", satu jalur jalan di fork (salinan), satu lagi tetap di asli.

```pawn
new result, Variant:var = var_new(0);
if(amx_fork(.result = result))
{
    // ---- kode ini jalan di FORK (return true) ----
    pawn_guard(var);
    amx_yield(15);          // keluar dari fork, kirim 15 ke result
}
// ---- kode di sini jalan di AMX ASLI (amx_fork return false) ----
assert result == 15 && !var_valid(var);
```

Secara default `amx_fork` menyalin AMX machine saat ini dan menjalankan kode setelahnya. Di machine kloning fungsi return true; setelah fork keluar (return atau `amx_yield`), fork dihancurkan dan kode di AMX asli lanjut dengan `amx_fork` return false. Variabel `result` menerima nilai dari fork.

> Karena fork punya memori terpisah, menetapkan nilai langsung **tidak** memperbarui nilai asli. Pakai variabel `result`, atau `amx_var`/variant:

```pawn
new result;
new Var:ref = amx_var(result);
if(amx_fork())
{
    amx_set(ref, 50);   // lewat reference, memperbarui yang asli
    amx_yield();
}
assert result == 50;
```

**Tingkat forking** (argumen pertama `amx_fork`):

| Level | Yang disalin |
|-------|--------------|
| `fork_exec` | hanya register, tanpa salin memori |
| `fork_data` | stack + heap (opsional static data via `use_data`), tanpa kloning machine |
| `fork_machine` | seluruh AMX machine |

Pseudo-statement `amx_forked` menyediakan sintaks blok yang lebih rapi (otomatis memanggil `amx_end_fork` di akhir):

```pawn
new result;
amx_forked(.result = result)
{
    task_yield(1);
}
assert result == 1;
```

## Forking untuk threading

Karena banyak thread tidak bisa jalan di satu AMX machine, forking adalah solusi membuat thread independen. Fork akan menjaga AMX machine tetap hidup.

```pawn
new result;
amx_forked(.result = result)
{
    task_yield(1);
    threaded(sync_explicit)
    {
        thread_sleep(1000);
        print("Thread end");
    }
    print("Fork end");      // setelah 1 detik
}
assert result == 1;          // langsung
```

Kamu bahkan bisa menjalankan banyak thread dengan kode yang sama bersamaan:

```pawn
for(new i = 0; i < 5; i++)
{
    amx_forked() threaded(sync_explicit)
    {
        thread_sleep(1000 + i*100);
        printf("Thread %d ends", i);
    }
}
print("Threads are started");
```

Tiap thread punya salinan memori sendiri yang independen. Digabung dengan [task](Tasks), kamu bisa menjalankan kode sinkron setelah semua thread selesai (lihat `task_all`).

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Reference | `amx_var`, `amx_var_arr`, `amx_set`, `amx_get`, `amx_valid`, `amx_delete` |
| Forking | `amx_fork`, `amx_forked` (pseudo-statement), `amx_end_fork`, `amx_commit`, `amx_yield` |
| Level fork | `fork_exec`, `fork_data`, `fork_machine` |
| Info | `amx_handle`, `amx_encode_value`, `amx_decode_value` |

---

Topik terkait: [Threading](Threading), [Tasks](Tasks), [Garbage collection dan resource management](Garbage-collection-and-resource-management).
