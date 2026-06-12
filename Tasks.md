# Tasks

Pemrograman SA-MP/open.mp itu pada dasarnya **event-based**: kamu menulis callback (`OnPlayerConnect`, `OnPlayerDeath`, dst) dan menunggu server memanggilnya. Masalahnya, kalau kamu butuh "tunggu 3 detik lalu lakukan X", kamu harus pecah kode jadi banyak fungsi public + `SetTimer`, dan logika yang seharusnya nyambung jadi berserakan ke mana-mana.

**Task** mengubah cara berpikir ini. Anggap task itu seperti **nomor antrian di bank**: kamu ambil nomor, lalu bebas duduk dan melakukan hal lain. Saat nomormu dipanggil (task selesai), kamu lanjut. Kamu **tidak perlu berdiri mematung** menunggu (non-blocking), server tetap jalan normal.

Idenya terinspirasi dari C# (sintaks `await`) dan Lua (semantik coroutine).

```
  Tanpa task (SetTimer):           Dengan task (await):
  fungsiA() --+                    fungsiA()
              | SetTimer 3s        {
  fungsiB() <-+  (kode terpisah)     ...
                                     await task_ms(3000);  <- pause di sini
                                     ...                      lanjut otomatis
                                   }  (semua dalam 1 alur)
```

* [Konsep task dan await](#konsep-task-dan-await)
* [Masalah "fungsi harus return" (yield)](#masalah-fungsi-harus-return)
* [Timer: menunggu waktu](#timer-menunggu-waktu)
* [Menunggu sebuah event](#menunggu-sebuah-event)
* [Lifetime task](#lifetime-task)
* [Menggabungkan task](#menggabungkan-task)
* [Error dan pembatalan task](#error-dan-pembatalan-task)
* [Daftar native penting](#daftar-native-penting)

## Konsep task dan await

Task punya **awal** dan **akhir**. Dia mulai dengan sebuah aksi, melakukan "kerja", lalu masuk state "finished" (opsional dengan hasil/result). Script bisa "menunggu" task selesai secara **non-blocking**.

```pawn
new Task:end_task;

public OnFilterScriptInit()
{
    end_task = task_new();
    await end_task;          // pause di sini sampai task selesai
    print("Goodbye");
}

public OnFilterScriptExit()
{
    task_set_result(end_task, 0);   // ini yang menyelesaikan task -> "Goodbye" tercetak
}
```

`await` (alias native `task_await`) mem-pause eksekusi public function saat ini, dan memaksa fungsi itu return. State abstract machine disimpan bersama task. Begitu task selesai (lewat `task_set_result` atau dari luar), state tadi dipulihkan dan eksekusi dilanjutkan dari titik `await`.

## Masalah "fungsi harus return"

Karena public function **harus** return saat di-pause, kadang ini bikin bug halus:

```pawn
public OnPlayerUpdate()
{
    await task_ms(1000);
    return true;            // BUG: saat pause, fungsi terlanjur return 0 (false)!
}
```

`OnPlayerUpdate` yang return false menyebabkan desync semua pemain. Solusinya: `yield` (alias `task_yield`) menyimpan nilai return yang akan dipakai saat fungsi terpaksa return:

```pawn
public OnPlayerUpdate(playerid)
{
    yield true;            // "kalau aku terpaksa return saat pause, pakai true"
    await task_ms(1000);
    return false;
}
```

Cara lain: panggil fungsi public lain secara tidak langsung, supaya yang ter-pause adalah fungsi anak, bukan `OnPlayerUpdate`:

```pawn
public OnPlayerUpdate(playerid)
{
    CallLocalFunction(#PostPlayerUpdate, "d", playerid);
    return true;
}

forward PostPlayerUpdate(playerid);
public PostPlayerUpdate(playerid)
{
    await task_ms(1000);   // yang pause PostPlayerUpdate, OnPlayerUpdate aman
    //...
}
```

## Timer: menunggu waktu

Ada dua cara menunggu: sejumlah **milidetik**, atau sejumlah **server tick**.

```pawn
public OnPlayerConnect(playerid)
{
    SendClientMessage(playerid, -1, "Connected");
    wait_ticks(1);                                 // tunggu 1 tick
    SendClientMessage(playerid, -1, "Hello!");
}
```

```pawn
SendClientMessage(playerid, -1, "Goodbye!");
wait_ticks(1);    // pastikan pesan tampil dulu
Kick(playerid);   // baru kick
```

`wait_ms` dan `wait_ticks` setara dengan `await task_ms` dan `await task_ticks`.

> **Catatan:** beda dengan `SetTimer`, interval 0 **tidak** melewati tick apa pun. Untuk menunggu 1 tick (sampai tick berikutnya), pakai nilai 1. Kalau kamu beri angka negatif, task tidak akan pernah selesai.

## Menunggu sebuah event

Lebih berguna lagi: menunggu sampai sebuah aksi terjadi. Caranya pakai **additional callback handler** lewat `pawn_register_callback`. Satu callback bisa punya lebih dari satu handler.

Specifier `e` merujuk ke instance pasangan event-delegate, sehingga handler bisa meng-unregister dirinya sendiri (single-fire handler):

```pawn
public OnFilterScriptInit()
{
    pawn_register_callback(#OnPlayerConnect, #MyPlayerConnect, _, "e");
}

forward MyPlayerConnect(CallbackHandler:id, playerid);
public MyPlayerConnect(CallbackHandler:id, playerid)
{
    pawn_unregister_callback(id);   // pecat diri sendiri setelah sekali jalan
    //...
}
```

Gabungkan teknik ini dengan task untuk membuat "tunggu sampai pemain X kembali":

```pawn
stock Task:WhenPlayerReturns(playerid)
{
    new name[MAX_PLAYER_NAME];
    GetPlayerName(playerid, name, sizeof name);
    new Task:t = task_new();
    pawn_register_callback(#OnPlayerConnect, #SingleFireNameTaskHandler, _, "eds", t, name);
    return t;
}

forward SingleFireNameTaskHandler(CallbackHandler:id, Task:task, name[], playerid);
public SingleFireNameTaskHandler(CallbackHandler:id, Task:task, name[], playerid)
{
    new name2[16];
    GetPlayerName(playerid, name2, sizeof name2);
    if(!strcmp(name, name2))
    {
        pawn_unregister_callback(id);
        task_set_result(task, playerid);   // selesaikan task
    }
}

public OnPlayerDisconnect(playerid, reason)
{
    printf("%d disconnected!", playerid);
    playerid = await(WhenPlayerReturns(playerid));   // tunggu dia balik
    printf("%d is back!", playerid);
}
```

## Lifetime task

Task disimpan di satu pool dan dikumpulkan secara agresif. Karena fungsinya memberi tahu kode lain bahwa sebuah event selesai, task **tidak perlu hidup lama** setelah selesai. Saat `task_set_result` dipanggil, handler-nya dijalankan lalu task langsung dihancurkan.

Untuk memperpanjang lifetime ada `task_keep` (jangan hancurkan setelah selesai) dan `task_reset` (reset ke state awal agar bisa dipakai ulang), tapi penggunaannya tidak disarankan kecuali perlu.

## Menggabungkan task

```pawn
new Task:t = Task:task_any(t1, t2);   // selesai begitu SALAH SATU selesai
new Task:t = Task:task_all(t1, t2);   // selesai saat SEMUA selesai
```

`task_any` selesai segera setelah salah satu input task selesai (memakai hasilnya). `task_all` butuh semua input selesai, mengembalikan task terakhir yang selesai. Hasilnya perlu di-retag ke `Task:`.

## Error dan pembatalan task

Selain state "completed", task juga bisa menyimpan AMX error kalau aksinya gagal (state "faulted"):

```pawn
new Task:t = task_new();
task_set_error_ms(t, amx_err_exit, 1000);   // task gagal setelah 1 detik
await t;                                      // memanggil error saat di-await
```

`await` internalnya memanggil `task_wait` (menunggu state berubah) lalu `task_get_result` (yang me-raise error kalau task faulted).

Untuk **membatalkan** task tanpa menangani error, biasanya aman cukup dengan `task_delete`. Menghapus task akan menghentikan semua eksekusi yang menunggunya, tanpa memory leak. (Untuk kasus yang ada pembuatan resource eksplisit, pakai `pawn_guard` atau lihat [Handles](Handles).)

## Daftar native penting

| Kategori | Native |
|----------|--------|
| Membuat | `task_new`, `task_ms`, `task_ticks`, `task_any`, `task_all` |
| Menunggu | `task_await` (`await`), `task_wait`, `wait_ms`, `wait_ticks`, `task_yield` (`yield`) |
| Menyelesaikan | `task_set_result`, `task_set_error`, `task_set_result_ms`, `task_set_error_ms` |
| Hasil/state | `task_get_result`, `task_state`, `task_completed`, `task_faulted`, `task_valid` |
| Lifetime | `task_keep`, `task_reset`, `task_delete`, `task_bind`, `task_detach` |
| Callback | `pawn_register_callback`, `pawn_unregister_callback` |
| Lanjutan | `task_config`, `pawn_guard` |

---

Topik terkait: [Handles](Handles), [Threading](Threading), [Garbage collection dan resource management](Garbage-collection-and-resource-management).
