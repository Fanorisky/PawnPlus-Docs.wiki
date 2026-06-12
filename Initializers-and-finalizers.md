# Initializers and finalizers

Saat membangun sistem modular, kamu sering butuh kode yang jalan **otomatis saat script di-load** (untuk setup objek) dan **saat script di-unload** (untuk cleanup). Di Pawn biasa kamu mengandalkan `OnFilterScriptInit`/`OnGameModeInit` dan exit-nya, tapi itu satu titik terpusat yang jadi berantakan kalau banyak modul.

**Initializer** dan **finalizer** PawnPlus menyelesaikan ini. Anggap ini seperti **tombol on/off otomatis per modul**: tiap modul mendaftarkan sendiri kode "saat nyala" dan "saat mati"-nya, tanpa harus menumpuk semuanya di satu callback.

```
  Script LOAD                          Script UNLOAD
      │                                     │
      ├─ initializer modul A  ◄──┐          ├─ finalizer modul C
      ├─ initializer modul B     │ urutan   ├─ finalizer modul B
      ├─ initializer modul C     │ kebalikan├─ finalizer modul A
      ▼                          └──────────▼
   main() & kode lain jalan          AMX dihancurkan
```

* [Cara mendefinisikan](#cara-mendefinisikan)
* [Urutan pemanggilan](#urutan-pemanggilan)
* [Daftar native penting](#daftar-native-penting)

## Cara mendefinisikan

Initializer adalah **public function apa pun** yang namanya diawali `_pp@on_init@`. Finalizer diawali `_pp@on_exit@`. Sisa nama bebas, asal unik. Satu modul boleh punya berapa pun initializer/finalizer.

```pawn
forward _pp@on_init@module1();
public _pp@on_init@module1()
{
    print("Module loaded!");
}

forward _pp@on_exit@module1();
public _pp@on_exit@module1()
{
    print("Module unloaded!");
}
```

Kalau `PP_SYNTAX_ON_INIT` atau `PP_SYNTAX_ON_EXIT` didefinisikan, ada macro yang lebih ringkas:

```pawn
pawn_on_init[module1]
{
    print("Module loaded!");
}

pawn_on_exit[module1]
{
    print("Module unloaded!");
}
```

> `module1` di sini tidak harus punya makna apa pun, dia cuma suffix agar nama fungsinya unik.

## Urutan pemanggilan

Initializer dipanggil **sebelum** fungsi non-initializer mana pun, bahkan sebelum `main`. Sebaliknya, finalizer dipanggil **setelah** semua fungsi lain, tepat sebelum script di-unload.

Lebih tepatnya, initializer dipanggil segera setelah dua kondisi terpenuhi:

1. Semua native function yang dipakai script sudah ter-register.
2. Semua plugin yang di-load **sebelum** PawnPlus sudah menginisialisasi script.

> Kondisi kedua memungkinkanmu memperbaiki konflik dengan plugin lain yang berharap `AmxLoad` dipanggil sebelum native apa pun, dengan menempatkan PawnPlus **setelah** plugin tersebut di urutan loading.

**Urutan antar initializer:** ditentukan implementasi AMX, yaitu sesuai urutan kemunculannya. Pada compiler standar, public function diurutkan secara leksikografis. Trik praktis: tambahkan `0` di awal nama agar dipanggil lebih dulu.

```pawn
public _pp@on_init@0core()   { /* jalan duluan */ }
public _pp@on_init@module1() { /* jalan setelah core */ }
```

**Finalizer** dipanggil dalam urutan **kebalikan** dari initializer (dari index tertinggi ke 0). Jadi kalau dua initializer membentuk dependency dari urutannya, finalizer pasangannya tidak akan merusak dependency itu.

## Daftar native penting

| Kategori | Item |
|----------|------|
| Prefix fungsi | `_pp@on_init@<nama>`, `_pp@on_exit@<nama>` |
| Macro | `pawn_on_init[<nama>]`, `pawn_on_exit[<nama>]` |
| Define syntax | `PP_SYNTAX_ON_INIT`, `PP_SYNTAX_ON_EXIT` |
| Terkait | `amx_guard` |

---

Topik terkait: [AMX](AMX), [Garbage collection dan resource management](Garbage-collection-and-resource-management), [Tasks](Tasks).
