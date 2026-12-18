Berbasis empat set data dari [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), perbandingan `icode` dengan `moonbitlang/protobuf` resmi dan pustaka standar `@json` dilakukan pada lingkungan Native (Apple M2 Max) dan Wasm-GC (moonrun release):

- Dibandingkan `moonbitlang/protobuf`: throughput rata-rata geometris serialisasi target ganda meningkat 16.5x, deserialisasi meningkat 10.8x, ukuran asli berkurang 57.5%
- Dibandingkan `core/json`: throughput rata-rata geometris serialisasi target ganda meningkat 23.6x, deserialisasi meningkat 28.8x, ukuran asli berkurang 87.6%

![Perbandingan throughput serialisasi dan deserialisasi MoonBit (Native dan Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Perbandingan ukuran pengodean MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Peningkatan throughput rata-rata geometris dibandingkan `moonbitlang/protobuf`: serialisasi 31.0x, deserialisasi 8.9x
- Peningkatan throughput rata-rata geometris dibandingkan `core/json`: serialisasi 33.1x, deserialisasi 26.7x

- `log` (10.000 log terstruktur): throughput serialisasi `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; throughput deserialisasi `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25.000 segitiga 3D): throughput serialisasi `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; throughput deserialisasi `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 arsip pemain bersarang): throughput serialisasi `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; throughput deserialisasi `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1.000 pembaruan entitas): throughput serialisasi `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; throughput deserialisasi `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Peningkatan throughput rata-rata geometris dibandingkan `moonbitlang/protobuf`: serialisasi 8.8x, deserialisasi 13.0x
- Peningkatan throughput rata-rata geometris dibandingkan `core/json`: serialisasi 16.8x, deserialisasi 31.1x

- `log` (10.000 log terstruktur): throughput serialisasi `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; throughput deserialisasi `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25.000 segitiga 3D): throughput serialisasi `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; throughput deserialisasi `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 arsip pemain bersarang): throughput serialisasi `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; throughput deserialisasi `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1.000 pembaruan entitas): throughput serialisasi `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; throughput deserialisasi `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Ukuran pengodean dan ringkasan deterministik

- `log` (10.000 log terstruktur): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (hemat 59,4%), `json` 1,76 MiB (hemat 80,5%)
- `mesh` (25.000 segitiga 3D): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (hemat 40,0%), `json` 7,47 MiB (hemat 86,6%)
- `minecraft_savedata` (500 arsip pemain bersarang): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (hemat 72.0%), `json` 1.64 MiB (hemat 90.0%)
- `mk48` (1.000 pembaruan entitas): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (hemat 52.2%), `json` 9.21 MiB (hemat 90.9%)
