# Threading

Pernah punya kode yang berat, misalnya loop besar untuk menghitung sesuatu, lalu seluruh server **freeze** sampai loop itu selesai? Itu karena Pawn berjalan di satu thread: selama kodemu jalan, semua hal lain (gerakan pemain, callback, dll) menunggu.

**Thread** memungkinkan kode berjalan **paralel** dengan thread utama server. Anggap thread itu seperti **mempekerjakan asisten**: kamu serahkan tugas berat ke asisten, kamu sendiri bebas melanjutkan melayani pemain, lalu asisten lapor saat selesai.

```
  Tanpa thread:                  Dengan thread:
  main --[loop berat]-- lanjut   main ----lanjut tanpa nunggu----
         server FREEZE                 \
                                        [loop berat di thread lain]
```

> **Keterbatasan penting:** Pawn/AMX tidak dirancang untuk multi-thread. Kamu **tidak bisa** membuat thread baru secara langsung, dan hanya **satu** potongan kode yang boleh berjalan pada satu AMX machine dalam satu waktu. Untuk membuat thread benar-benar independen, gabungkan dengan [AMX forking](AMX#forking).

* [Menjalankan kode threaded](#menjalankan-kode-threaded)
* [Sinkronisasi (race condition)](#sinkronisasi)
* [Callback saat thread berjalan](#callback)
* [Thread + Task](#thread-task)
* [Catatan tentang string](#catatan-string)
* [Daftar native penting](#daftar-native-penting)

## Menjalankan kode threaded

Karena keterbatasan tadi, alih-alih menentukan fungsi yang dijalankan, eksekusi kode "dipindahkan" ke thread baru:

```pawn
print("begin");
threaded(sync_explicit)
{
    for(new i = 0; i < 10000; i++) printf("%d", i);
}
print("end");
```

`threaded` adalah pseudo-statement, jalan pintas untuk membungkus blok dengan sepasang `thread_detach`/`thread_attach`. Yang pertama "melepas" kode ke thread terpisah, yang kedua menyatukannya kembali.

## Sinkronisasi

Perhatikan argumen `sync_explicit` tadi. Saat memanggil native function di dalam blok threaded, bisa muncul **race condition** (hasil bergantung urutan operasi paralel).

Untuk fungsi tanpa efek samping seperti `GetPlayerPos`, `strcmp`, `gettime`, ini tidak masalah. Tapi mengubah server rule saat ada yang membacanya bisa menghasilkan perilaku tak konsisten.

Ada dua mode:

| Mode | Perilaku | Kapan dipakai |
|------|----------|---------------|
| `sync_auto` | **semua** native call disinkronkan dengan process tick server (call di-pause sampai tick berikutnya, lalu dieksekusi) | sedikit native call ringan, kerja utama oleh script-mu |
| `sync_explicit` | native call jalan langsung di thread (kamu yang atur sinkronisasi) | kerja berat dilakukan oleh native function itu sendiri |

Aturannya: kalau kerjanya dilakukan native function, pakai `sync_explicit` (kalau tidak, fungsinya malah jalan sinkron dan percuma).

## Callback

Karena memori heap-stack dipakai bersama, **maksimal satu thread** boleh mengeksekusi kode di satu AMX machine. Artinya, callback **tidak bisa** jalan selama ada thread yang sedang menjalankan kode di AMX itu.

Thread di-pause saat: native call dalam mode auto-sync terjadi, blok threaded berakhir, atau `thread_sync` dipanggil. Saat thread di-pause, callback baru bisa jalan.

Contoh efeknya:

```pawn
public Work()
{
    printf("A");
    threaded(sync_explicit)
    {
        printf("B"); thread_sleep(500);
        printf("C"); thread_sleep(500);
        printf("D"); thread_sleep(500);
        printf("E");
    }
    printf("F");
}

public Timer() { printf("X"); }   // dijadwalkan via SetTimer
```

`Work` tidak melakukan sinkronisasi, jadi `Timer` tidak bisa jalan sampai blok selesai. Output: **`ABCDEXF`**.

Tapi kalau kamu sisipkan `thread_sync();` sebelum `printf("E")`, thread di-pause dan call yang tertunda dieksekusi, menghasilkan: **`ABCDXEF`**.

## Thread + Task

API task **tidak** thread-safe, jadi tidak disarankan memanggil fungsi task di dalam blok threaded. Kamu boleh menjalankan kode threaded di dalam continuation sebuah task, tapi tidak sebaliknya. `task_set_result` boleh dipanggil **setelah** blok threaded, atau di dalamnya kalau thread dalam mode auto-sync.

## Catatan string

Operasi modifikasi dan perbandingan [string](Strings) standar bersifat thread-safe (selama tidak pada string yang sama secara bersamaan). Tapi fungsi apa pun yang mengakses **string pool** **tidak** thread-safe.

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Menjalankan | `thread_detach`, `thread_attach`, `threaded` (pseudo-statement) |
| Sinkronisasi | `thread_sync`, `sync_auto`, `sync_explicit`, `sync_interrupt` |
| Kontrol | `thread_sleep` |

---

Topik terkait: [AMX](AMX) (forking untuk thread independen), [Tasks](Tasks), [Strings](Strings).
