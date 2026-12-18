Berdasarkan empat set data daripada [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), perbandingan dibuat antara `icode` dengan `moonbitlang/protobuf` rasmi dan pustaka standard `@json` di bawah Native (Apple M2 Max) dan Wasm-GC (moonrun release):

- Berbanding `moonbitlang/protobuf`: peningkatan purata geometri laluan penjujukan dwi-sasaran 16.5x, penyahjujukan meningkat 10.8x, saiz asal dikurangkan 57.5%
- Berbanding `core/json`: peningkatan purata geometri laluan penjujukan dwi-sasaran 23.6x, penyahjujukan meningkat 28.8x, saiz asal dikurangkan 87.6%

![Perbandingan laluan penjujukan dan penyahjujukan MoonBit (Native dan Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Perbandingan saiz pengekodan MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Peningkatan purata geometri laluan berbanding `moonbitlang/protobuf`: penjujukan 31.0x, penyahjujukan 8.9x
- Peningkatan purata geometri laluan berbanding `core/json`: penjujukan 33.1x, penyahjujukan 26.7x

- `log` (10,000 catatan log berstruktur): laluan penjujukan `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; laluan penyahjujukan `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 segitiga 3D): laluan penjujukan `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; laluan penyahjujukan `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 profil pemain bersarang): laluan penjujukan `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; laluan penyahjujukan `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 kemas kini entiti): laluan penjujukan `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; laluan penyahjujukan `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Peningkatan purata geometri laluan berbanding `moonbitlang/protobuf`: penjujukan 8.8x, penyahjujukan 13.0x
- Peningkatan purata geometri laluan berbanding `core/json`: penjujukan 16.8x, penyahjujukan 31.1x

- `log` (10,000 catatan log berstruktur): laluan penjujukan `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; laluan penyahjujukan `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 segitiga 3D): laluan penjujukan `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; laluan penyahjujukan `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 profil pemain bersarang): laluan penjujukan `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; laluan penyahjujukan `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 kemas kini entiti): laluan penjujukan `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; laluan penyahjujukan `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Saiz pengekodan dan ringkasan kebolehulangan

- `log` (10,000 log berstruktur): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (penjimatan 59.4%), `json` 1.76 MiB (penjimatan 80.5%)
- `mesh` (25,000 segi tiga 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (penjimatan 40.0%), `json` 7.47 MiB (penjimatan 86.6%)
- `minecraft_savedata` (500 fail pemain bersarang): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (penjimatan 72.0%), `json` 1.64 MiB (penjimatan 90.0%)
- `mk48` (1 ribu kemas kini entiti): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (penjimatan 52.2%), `json` 9.21 MiB (penjimatan 90.9%)
