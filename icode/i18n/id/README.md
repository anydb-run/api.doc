# anydb/icode

Pustaka serialisasi dan deserialisasi biner kolom MoonBit untuk target ganda Native (LLVM) dan Wasm-GC, yang menjaga kompatibilitas protokol wire little-endian secara byte-per-byte dengan versi Rust `icode` dan versi JS `@i18n.site/icode`.

Field sejenis direstrukturisasi secara per-kolom, dikombinasikan dengan kompresi bit, patching anomali PFOR, kamus segmen string, serta jalur SIMD v128 / skalar, menyeimbangkan throughput tinggi dan ukuran enkoding rendah.

## Instalasi dan Konfigurasi

Tambahkan dependensi runtime dalam proyek dan instal alat baris perintah code generation:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Konfigurasikan `moon.pkg` di direktori paket yang memerlukan enkoding/denkoding (menggunakan namespace atribut tool eksternal MoonBit `#icode.*`, nol peringatan dari kompilator, tidak perlu menonaktifkan peringatan apa pun):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Memulai dengan Cepat

Tandai pada struct atau enum dengan `#icode._` (atau tandai secara terpisah dengan `#icode.encode` / `#icode.decode`):

```moonbit
#icode._
pub enum Kind {
  Sensor
  Gateway
}

#icode._
pub struct Metric {
  id : UInt
  kind : Kind
  label : String
  value : Float
}
```

Jalankan `icode-gen` untuk menghasilkan kode enkode/demode `*.icode.mbt` di direktori yang sama (gunakan `icode-gen --check` untuk mode verifikasi CI):

```bash
icode-gen
icode-gen --check
```

Langsung serialisasi atau deserialisasi dalam kode bisnis:

```moonbit
// Enkode dan decode langsung
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Reuse buffer output untuk mengurangi alokasi memori
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Batas panjang decode kustom (melindungi dari input cacat yang disengaja)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Komposisi Modul

- `anydb/icode/lib`: runtime biner kolom inti (`Encode`, `Decode`, `Out`, `IcodeError`, dekoder kompresi SIMD dan skalar)
- `anydb/icode/ast`: pustaka penganalisis sintaks dan generator kode `#icode.*` yang berbasis `moonbitlang/parser`
- `anydb/icode/icode-gen`: alat code generation executable mandiri `icode-gen`, memindai sumber kode dan menghasilkan `*.icode.mbt`

## Evaluasi Kinerja

Berdasarkan empat set benchmark `log`, `mesh`, `minecraft_savedata`, `mk48`, membandingkan `moonbitlang/protobuf` resmi dengan `@json` pada Native (Apple M2 Max) dan Wasm-GC (moonrun release):

- Dibandingkan `moonbitlang/protobuf`: throughput rata-rata geometris serialisasi untuk kedua target meningkat 16.5x (Native 31.0x, Wasm-GC 8.8x), deserialisasi meningkat 10.8x (Native 8.9x, Wasm-GC 13.0x), ukuran mentah berkurang 57.5%
- Dibandingkan `core/json`: throughput rata-rata geometris serialisasi untuk kedua target meningkat 23.6x (Native 33.1x, Wasm-GC 16.8x), deserialisasi meningkat 28.8x (Native 26.7x, Wasm-GC 31.1x), ukuran mentah berkurang 87.6%

![Perbandingan throughput serialisasi dan deserialisasi MoonBit (Native dan Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Perbandingan ukuran enkoding MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
