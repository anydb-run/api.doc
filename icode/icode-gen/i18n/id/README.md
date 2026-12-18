# icode-gen

Alat baris perintah untuk menghasilkan kode statis dari `anydb/icode`, yang mengurai atribut eksternal `#icode.*` berdasarkan sintaksis resmi `moonbitlang/parser` dan menghasilkan kode enkode-dekode tanpa refleksi.

## Instalasi

```bash
moon install anydb/icode/icode-gen
```

Secara default, diinstal ke `~/.moon/bin/icode-gen`.

## Penggunaan baris perintah

Jalankan di direktori root proyek atau direktori yang ditentukan:

```bash
# Pindai direktori saat ini dan hasilkan atau perbarui *.icode.mbt
icode-gen

# Hanya pindai paket atau file yang ditentukan
icode-gen src/model.mbt lib/

# Periksa apakah file yang dihasilkan sudah terbaru (cocok untuk CI; jika kedaluwarsa, kembalikan kode keluar non-nol)
icode-gen --check
```

## Konfigurasi dan anotasi

Konfigurasikan `moon.pkg` di direktori paket yang menggunakan `#icode.*` (atribut alat eksternal dua segmen secara alami bebas peringatan, tidak perlu menonaktifkan peringatan kompilator apa pun):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

`icode-gen` akan secara otomatis membaca `@alias` (default `@icode`; jika mengimpor langsung `"anydb/icode/lib"` tanpa alias, maka menggunakan `@lib`) dari `moon.pkg` di direktori paket.

Anotasi untuk tipe dan field yang didukung:

- `#icode._`: Menghasilkan encoder dan decoder secara bersamaan
- `#icode.encode` / `#icode.decode`: Hanya menghasilkan logika enkode atau dekode (dapat ditandai secara terpisah atau gabungan)
- `#icode.default` (ditandai pada struct atau field terakhir): Memungkinkan pengisian field terakhir yang hilang dengan `Default::default()` saat mendekode data lama
- `#icode.default(expr)` (ditandai pada field): Field yang hilang diinisialisasi dengan ekspresi default kustom
- `#icode.skip`: Melewatkan serialisasi dan deserialisasi untuk field tersebut

## Aturan pemindaian direktori

`icode-gen` hanya memproses file sumber `.mbt` biasa, dan melewatkan `*.icode.mbt`, `*_test.mbt`, serta `*_wbtest.mbt`. Saat memindai, alat ini secara otomatis melewatkan direktori build, dependensi, dan tersembunyi berikut, serta tidak mengikuti tautan simbolis untuk menghindari kesalahan akibat tautan yang tidak valid:

- Semua direktori yang diawali dengan `.` (seperti `.git`, `.mooncakes`, `.repos`, `.agents`)
- Direktori `_build`, `target`, `node_modules`, `doc`, `_tmpl`, serta `*.dSYM` (simbol debug)
