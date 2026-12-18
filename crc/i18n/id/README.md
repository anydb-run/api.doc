# crc

Pustaka checksum redundansi siklik yang diimplementasikan sepenuhnya dengan MoonBit, sekaligus mendukung target Native, Wasm-GC, Wasm, dan JS.

Menyediakan bawaan CRC16-XMODEM, CRC16-CCITT-FALSE, serta CRC32 dan CRC32C dengan optimasi tabel pencarian paralel, dan menawarkan kalkulator aliran inkremental serta antarmuka penggabungan matriks GF(2).

## Contoh penggunaan

Impor ke dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Hitung sekali jalan atau hitung secara inkremental per blok lalu gabungkan checksum:

```moonbit
// Hitung CRC16-XMODEM, CRC32, dan CRC32C sekali jalan
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Atur ulang dan gunakan kembali setelah menghitung secara inkremental per blok
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Gabungkan checksum dari dua bagian data tanpa memerlukan data aslinya
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritma dan fitur

- Semua antarmuka menerima `BytesView`, sehingga pembacaan berdasarkan potongan tidak memerlukan penyalinan
- CRC32 dan CRC32C menggunakan perulangan utama berbasis tabel pencarian terpotong, memproses beberapa byte sekaligus dalam setiap iterasi untuk meningkatkan daya olah data berukuran besar
- `crc32_combine` dan `crc32c_combine` berbasis pengenaan pangkat cepat matriks GF(2), sehingga dapat menggabungkan checksum per bagian dalam waktu logaritmik

## Deskripsi antarmuka

### Checksum enam belas bit

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: menghitung CRC16-XMODEM sekali jalan untuk irisan byte atau string ASCII murni (nilai awal adalah semua nol, cocok untuk hashing slot klaster)
- `crc16_ccitt(data)`: menghitung CRC16-CCITT-FALSE sekali jalan
- `Crc16::xmodem()` / `Crc16::ccitt()`: membuat kalkulator inkremental yang digunakan bersama `update(chunk)`, `finalize()`, dan `reset()`

### Checksum tiga puluh dua bit

- `crc32(data)` / `crc32c(data)`: menghitung checksum IEEE 802.3 dan Castagnoli sekali jalan
- `Crc32::ieee()` / `Crc32::castagnoli()`: membuat kalkulator inkremental yang digunakan bersama `update(chunk)`, `finalize()`, dan `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: menggabungkan checksum dari dua bagian yang bersebelahan menjadi checksum data hasil penyambungan

Kode sumber dan pengujian tersedia di [crc](https://github.com/anydb-run/api/tree/main/crc).
