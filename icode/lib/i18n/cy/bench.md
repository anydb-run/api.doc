Ar sail pedwar set ddata o [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), dan amgylcheddau Native (Apple M2 Max) a Wasm-GC (moonrun release), cymhariaethir `icode` â `moonbitlang/protobuf` swyddogol a `@json` y llyfrgell safonol:

- O'i gymharu â `moonbitlang/protobuf`: mae cyfartaledd geometrig trwythiant deunyddio ddwy darged wedi cynyddu 16.5x, mae trwythiant daddeunyddio wedi cynyddu 10.8x, ac mae'r maint gwreiddiol wedi lleihau 57.5%
- O'i gymharu â `core/json`: mae cyfartaledd geometrig trwythiant deunyddio ddwy darged wedi cynyddu 23.6x, mae trwythiant daddeunyddio wedi cynyddu 28.8x, ac mae'r maint gwreiddiol wedi lleihau 87.6%

![Cymhariaeth o drwythiant deunyddio a daddeunyddio MoonBit (Native a Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Cymhariaeth maint codio MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Cynnydd cyfartaledd geometrig trwythiant o'i gymharu â `moonbitlang/protobuf`: deunyddio 31.0x, daddeunyddio 8.9x
- Cynnydd cyfartaledd geometrig trwythiant o'i gymharu â `core/json`: deunyddio 33.1x, daddeunyddio 26.7x

- `log` (10,000 cofnod strwythuredig): trwythiant deunyddio `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; trwythiant daddeunyddio `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 triongl 3D): trwythiant deunyddio `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; trwythiant daddeunyddio `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 ffeil chwaraewr nythog): trwythiant deunyddio `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; trwythiant daddeunyddio `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 diweddariad entiti): trwythiant deunyddio `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; trwythiant daddeunyddio `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Cynnydd cyfartaledd geometrig trwythiant o'i gymharu â `moonbitlang/protobuf`: deunyddio 8.8x, daddeunyddio 13.0x
- Cynnydd cyfartaledd geometrig trwythiant o'i gymharu â `core/json`: deunyddio 16.8x, daddeunyddio 31.1x

- `log` (10,000 cofnod strwythuredig): trwythiant deunyddio `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; trwythiant daddeunyddio `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 triongl 3D): trwythiant deunyddio `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; trwythiant daddeunyddio `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 ffeil chwaraewr nythog): trwythiant deunyddio `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; trwythiant daddeunyddio `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 diweddariad entiti): trwythiant deunyddio `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; trwythiant daddeunyddio `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Maint codio a chrynodeb pendant

- `log` (10 mil o gofnodion strwythuredig): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (arbediad 59.4%), `json` 1.76 MiB (arbediad 80.5%)
- `mesh` (25 mil o drionglau 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (arbediad 40.0%), `json` 7.47 MiB (arbediad 86.6%)
- `minecraft_savedata`（500 o broffiliau chwaraewr nythol）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（arbed 72.0%），`json` 1.64 MiB（arbed 90.0%）
- `mk48`（1,000 o ddiweddariadau entiti）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（arbed 52.2%），`json` 9.21 MiB（arbed 90.9%）
