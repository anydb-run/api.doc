# crc

Pustaka semakan redundansi kitaran yang dilaksanakan sepenuhnya dalam MoonBit, dengan sokongan untuk sasaran Native, Wasm-GC, Wasm dan JS.

Termasuk CRC16-XMODEM, CRC16-CCITT-FALSE, serta CRC32 dan CRC32C yang dioptimumkan dengan jadual carian selari, dan menyediakan pengira aliran berperingkat serta antara muka penggabungan matriks GF(2).

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/crc",
}
```

Kira sekali gus atau kira secara berperingkat mengikut blok dan gabungkan nilai semakan:

```moonbit
// Kira CRC16-XMODEM, CRC32 dan CRC32C sekali gus
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// Tetapkan semula dan guna semula selepas pengiraan berperingkat mengikut blok
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// Gabungkan nilai semakan bagi dua data tanpa memerlukan data asal
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## Algoritma dan ciri

- Semua antara muka menerima `BytesView`, membolehkan pembacaan secara cebisan tanpa penyalinan
- CRC32 dan CRC32C menggunakan gelung utama dengan jadual carian berkepingan, memproses beberapa bait serentak dalam setiap lelaran untuk meningkatkan daya pemprosesan data bersaiz besar
- `crc32_combine` dan `crc32c_combine` berasaskan kuasa pantas matriks GF(2), menggabungkan nilai semakan bersegmen dalam masa logaritma

## Penerangan antara muka

### Semakan enam belas bit

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: Kira CRC16-XMODEM sekali gus untuk cebisan bait atau rentetan ASCII tulen (nilai awal ialah sifar sepenuhnya, sesuai untuk hash slot kluster)
- `crc16_ccitt(data)`: Kira CRC16-CCITT-FALSE sekali gus
- `Crc16::xmodem()` / `Crc16::ccitt()`: Bina pengira berperingkat untuk digunakan bersama `update(chunk)`, `finalize()`, dan `reset()`

### Semakan tiga puluh dua bit

- `crc32(data)` / `crc32c(data)`: Kira nilai semakan IEEE 802.3 dan Castagnoli sekali gus
- `Crc32::ieee()` / `Crc32::castagnoli()`: Bina pengira berperingkat untuk digunakan bersama `update(chunk)`, `finalize()`, dan `reset()`
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: Gabungkan nilai semakan bagi dua segmen bersebelahan menjadi nilai semakan data yang digabungkan

Kod sumber dan ujian boleh didapati di [crc](https://github.com/anydb-run/api/tree/main/crc).
