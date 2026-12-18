На основу четири скупа података из [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), у Native (Apple M2 Max) и Wasm-GC (moonrun release) окружењу, `icode` је поређен са званичним `moonbitlang/protobuf` и стандардном библиотеком `@json`:

- У поређењу са `moonbitlang/protobuf`: геометријски просек пропусне моћи серијализације за обе циљне платформе повећан за 16,5x, а десеријализације за 10,8x; изворна величина смањена за 57,5%
- У поређењу са `core/json`: геометријски просек пропусне моћи серијализације за обе циљне платформе повећан за 23,6x, а десеријализације за 28,8x; изворна величина смањена за 87,6%

![Поређење пропусне моћи серијализације и десеријализације у MoonBit (Native и Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Поређење обима кодирања у MoonBit-у (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD):

- У поређењу са `moonbitlang/protobuf` повећање геометријског просека пропусне моћи: серијализација 31,0x, десеријализација 8,9x
- У поређењу са `core/json` повећање геометријског просека пропусне моћи: серијализација 33,1x, десеријализација 26,7x

- `log` (10.000 структурисаних логова): пропусна моћ серијализације `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; пропусна моћ десеријализације `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 3D троуглова): пропусна моћ серијализације `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; пропусна моћ десеријализације `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 угнежђених профила играча): пропусна моћ серијализације `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; пропусна моћ десеријализације `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 ажурирања ентитета): пропусна моћ серијализације `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; пропусна моћ десеријализације `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release):

- У поређењу са `moonbitlang/protobuf` повећање геометријског просека пропусне моћи: серијализација 8,8x, десеријализација 13,0x
- У поређењу са `core/json` повећање геометријског просека пропусне моћи: серијализација 16,8x, десеријализација 31,1x

- `log` (10.000 структурисаних логова): пропусна моћ серијализације `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; пропусна моћ десеријализације `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 3D троуглова): пропусна моћ серијализације `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; пропусна моћ десеријализације `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 угнежђених профила играча): пропусна моћ серијализације `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; пропусна моћ десеријализације `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 ажурирања ентитета): пропусна моћ серијализације `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; пропусна моћ десеријализације `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Обим кодирања и детерминистички резиме

- `log` (10 хиљада структурисаних логова): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (уштеда 59,4%), `json` 1,76 MiB (уштеда 80,5%)
- `mesh` (25 хиљада 3D троуглова): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (уштеда 40,0%), `json` 7,47 MiB (уштеда 86,6%)
- `minecraft_savedata`（500 угнежђених профила играча）: `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (уштеда 72.0%), `json` 1.64 MiB (уштеда 90.0%)
- `mk48` (1 хиљада ажурирања ентитета): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (уштеда 52.2%), `json` 9.21 MiB (уштеда 90.9%)
