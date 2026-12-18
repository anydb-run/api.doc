Врз основа на четирите набори податоци од [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), во Native (Apple M2 Max) и Wasm-GC (moonrun release), `icode` се споредува со официјалниот `moonbitlang/protobuf` и стандардната библиотека `@json`:

- Во споредба со `moonbitlang/protobuf`: двоцелна серијализација — геометриска средна на протокот зголемена за 16.5x, десеријализација зголемена за 10.8x, изворен волумен намален за 57.5%
- Во споредба со `core/json`: двоцелна серијализација — геометриска средна на протокот зголемена за 23.6x, десеријализација зголемена за 28.8x, изворен волумен намален за 87.6%

![Споредба на протокот при серијализација и десеријализација во MoonBit (Native и Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Споредба на обемите на кодирање во MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Во споредба со `moonbitlang/protobuf` — геометриска средна на протокот зголемена: серијализација 31.0x, десеријализација 8.9x
- Во споредба со `core/json` — геометриска средна на протокот зголемена: серијализација 33.1x, десеријализација 26.7x

- `log` (10 000 структурни дневнички записи): проток при серијализација `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; проток при десеријализација `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 000 3D триаголници): проток при серијализација `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; проток при десеријализација `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 вгнездени профилни податоци на играчи): проток при серијализација `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; проток при десеријализација `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 000 ажурирања на ентитети): проток при серијализација `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; проток при десеријализација `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Во споредба со `moonbitlang/protobuf` — геометриска средна на протокот зголемена: серијализација 8.8x, десеријализација 13.0x
- Во споредба со `core/json` — геометриска средна на протокот зголемена: серијализација 16.8x, десеријализација 31.1x

- `log` (10 000 структурни дневнички записи): проток при серијализација `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; проток при десеријализација `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 000 3D триаголници): проток при серијализација `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; проток при десеријализација `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 вгнездени профилни податоци на играчи): проток при серијализација `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; проток при десеријализација `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 000 ажурирања на ентитети): проток при серијализација `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; проток при десеријализација `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Обем на кодирање и детерминистички дигест

- `log` (10.000 структурирани дневнички записи): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (заштеда 59.4%), `json` 1.76 MiB (заштеда 80.5%)
- `mesh` (25.000 3D триаголници): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (заштеда 40.0%), `json` 7.47 MiB (заштеда 86.6%)
- `minecraft_savedata` (500 вгнездени профиле на играчи): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (заштеда 72.0%), `json` 1.64 MiB (заштеда 90.0%)
- `mk48` (1 илјада ажурирања на ентитети): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (заштеда 52.2%), `json` 9.21 MiB (заштеда 90.9%)
