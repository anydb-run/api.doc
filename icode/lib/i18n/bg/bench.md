Въз основа на четирите набора от данни от [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), при сравнение на `icode` с официалния `moonbitlang/protobuf` и стандартната библиотека `@json` в Native (Apple M2 Max) и Wasm-GC (moonrun release):

- В сравнение с `moonbitlang/protobuf`: геометричното средно на пропускателността при сериализация за двете цели се повишава с 16,5x, при десериализация – с 10,8x, а първоначалният размер намалява с 57,5%
- В сравнение с `core/json`: геометричното средно на пропускателността при сериализация за двете цели се повишава с 23,6x, при десериализация – с 28,8x, а първоначалният размер намалява с 87,6%

![Сравнение на пропускателността при сериализация и десериализация в MoonBit (Native и Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Сравнение на размера на кодирането на MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Повишение на геометричното средно на пропускателността в сравнение с `moonbitlang/protobuf`: сериализация 31,0x, десериализация 8,9x
- Повишение на геометричното средно на пропускателността в сравнение с `core/json`: сериализация 33,1x, десериализация 26,7x

- `log` (10 000 структурирани записи в дневника): пропускателност при сериализация `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; пропускателност при десериализация `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 3D триъгълника): пропускателност при сериализация `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; пропускателност при десериализация `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 вложени потребителски профила): пропускателност при сериализация `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; пропускателност при десериализация `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1000 актуализации на сущности): пропускателност при сериализация `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; пропускателност при десериализация `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Повишение на геометричното средно на пропускателността в сравнение с `moonbitlang/protobuf`: сериализация 8,8x, десериализация 13,0x
- Повишение на геометричното средно на пропускателността в сравнение с `core/json`: сериализация 16,8x, десериализация 31,1x

- `log` (10 000 структурирани записи в дневника): пропускателност при сериализация `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; пропускателност при десериализация `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 3D триъгълника): пропускателност при сериализация `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; пропускателност при десериализация `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 вложени потребителски профила): пропускателност при сериализация `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; пропускателност при десериализация `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1000 актуализации на сущности): пропускателност при сериализация `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; пропускателност при десериализация `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Размер на кодирането и детерминирани резюмета

- `log` (10 хиляди структурирани дневника): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (спестяване 59.4%), `json` 1.76 MiB (спестяване 80.5%)
- `mesh` (25 хиляди 3D триъгълника): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (спестяване 40.0%), `json` 7.47 MiB (спестяване 86.6%)
- `minecraft_savedata`（500 вложени потребителски профила）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（спестяване 72.0%），`json` 1.64 MiB（спестяване 90.0%）
- `mk48`（1 хиляда актуализации на сущности）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（спестяване 52.2%），`json` 9.21 MiB（спестяване 90.9%）
