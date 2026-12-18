# anydb/icode

Perpustakaan pengeseran dan penguraian binari berkolom untuk MoonBit yang menyasarkan dua platform, iaitu Native (LLVM) dan Wasm-GC, dengan keserasian protokol wayar byte kecil yang interoperable secara byte-per-byte dengan versi Rust `icode` dan versi JS `@i18n.site/icode`.

Medan sejenis disusun semula mengikut kolom, digabungkan dengan pemampatan bit, pembaikan PFOR bagi nilai luar biasa, kamus rentang bersegmen, dan laluan v128 SIMD / skalar, seimbangkan lewah tinggi dengan saiz kodan rendah.

## Pemasangan dan Konfigurasi

Tambah kebergantungan masa laksana dalam projek dan pasang alat baris perintah penjanaan kod:

```bash
moon add anydb/icode
moon install anydb/icode/icode-gen
```

Dalam direktori pakej yang memerlukan pengekodan dan penyahkodan, konfigurasikan `moon.pkg` (menggunakan ruang nama atribut alat luaran MoonBit `#icode.*`, pengkompil tidak mengeluarkan sebarang amaran, tiada keperluan untuk mematikan mana-mana amaran):

```moonbit
import {
  "anydb/icode/lib" @icode,
}
```

## Permulaan Pantas

Tandakan `#icode._` pada struktur atau enumerasi (atau tandakan `#icode.encode` / `#icode.decode` secara berasingan):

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

Jalankan `icode-gen` untuk menjana kod pengkodan dan penguraian `*.icode.mbt` dalam direktori yang sama (mod pengesahan CI menggunakan `icode-gen --check`):

```bash
icode-gen
icode-gen --check
```

Keser atau urai terus dalam kod perniagaan:

```moonbit
// Pengkodan dan penguraian terus
let raw = @icode.encode(value)
let restored : Metric = @icode.decode(raw)

// Gunakan semula penampan output untuk mengurangkan peruntukan memori
let out = @icode.Out::new()
let bytes = @icode.encode_with_out(value, out)

// Had panjang penguraian tersuai (cegah input cacat yang berniat jahat)
let checked : Metric = @icode.decode_with_limit(bytes, 1048576)
```

## Susunan Modul

- `anydb/icode/lib`: Masa laksana inti binari berkolom (`Encode`, `Decode`, `Out`, `IcodeError`, penguraian pemampatan SIMD dan skalar)
- `anydb/icode/ast`: Pustaka penghuraian sintaks dan penjanaan kod `#icode.*` berasaskan `moonbitlang/parser`
- `anydb/icode/icode-gen`: Alat penjana kod boleh laksana bebas `icode-gen`, imbas kod sumber dan jana `*.icode.mbt`

## Penilaian Prestasi

Berdasarkan empat set penanda aras `log`, `mesh`, `minecraft_savedata`, `mk48`, membandingkan `moonbitlang/protobuf` rasmi dengan `@json` pada Native (Apple M2 Max) dan Wasm-GC (moonrun release):

- Berbanding `moonbitlang/protobuf`: Purata geometri kadar pemprosesan pengekodan dwi-sasaran meningkat 16.5x (Native 31.0x, Wasm-GC 8.8x), penyahkodan meningkat 10.8x (Native 8.9x, Wasm-GC 13.0x), saiz asal berkurang 57.5%
- Berbanding `core/json`: Purata geometri kadar pemprosesan pengekodan dwi-sasaran meningkat 23.6x (Native 33.1x, Wasm-GC 16.8x), penyahkodan meningkat 28.8x (Native 26.7x, Wasm-GC 31.1x), saiz asal berkurang 87.6%

![Perbandingan kadar pemprosesan pengekodan dan penyahkodan MoonBit (Native dan Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Perbandingan saiz kodan MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)
