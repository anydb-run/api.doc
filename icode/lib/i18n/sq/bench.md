Duke përdorur katër grupet e të dhënave nga [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), në Native (Apple M2 Max) dhe Wasm-GC (moonrun release), krahasohet `icode` me `moonbitlang/protobuf` zyrtar dhe me `@json` të bibliotekës standarde:

- Krahasuar me `moonbitlang/protobuf`: prodhueshmëria mesatare gjeometrike e serializimit për dy objektiva u rrit 16.5x, e deserializimit 10.8x, ndërsa madhësia fillestare u zvogëlua me 57.5%
- Krahasuar me `core/json`: prodhueshmëria mesatare gjeometrike e serializimit për dy objektiva u rrit 23.6x, e deserializimit 28.8x, ndërsa madhësia fillestare u zvogëlua me 87.6%

![Krahasimi i prodhueshmërisë së serializimit dhe deserializimit të MoonBit (Native dhe Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Krahasimi i madhësisë së kodimit të MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Rritja e prodhueshmërisë mesatare gjeometrike krahasuar me `moonbitlang/protobuf`: serializimi 31.0x, deserializimi 8.9x
- Rritja e prodhueshmërisë mesatare gjeometrike krahasuar me `core/json`: serializimi 33.1x, deserializimi 26.7x

- `log` (10 mijë regjistra të strukturuar): prodhueshmëria e serializimit `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; prodhueshmëria e deserializimit `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 mijë trekëndësha 3D): prodhueshmëria e serializimit `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; prodhueshmëria e deserializimit `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 skedarë të ngjizur të lojtarëve): prodhueshmëria e serializimit `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; prodhueshmëria e deserializimit `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 mijë përditësime entitetej): prodhueshmëria e serializimit `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; prodhueshmëria e deserializimit `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Rritja e prodhueshmërisë mesatare gjeometrike krahasuar me `moonbitlang/protobuf`: serializimi 8.8x, deserializimi 13.0x
- Rritja e prodhueshmërisë mesatare gjeometrike krahasuar me `core/json`: serializimi 16.8x, deserializimi 31.1x

- `log` (10 mijë regjistra të strukturuar): prodhueshmëria e serializimit `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; prodhueshmëria e deserializimit `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 mijë trekëndësha 3D): prodhueshmëria e serializimit `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; prodhueshmëria e deserializimit `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 skedarë të ngjizur të lojtarëve): prodhueshmëria e serializimit `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; prodhueshmëria e deserializimit `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 mijë përditësime entitetej): prodhueshmëria e serializimit `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; prodhueshmëria e deserializimit `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Madhësia e kodimit dhe përmbledhjet deterministe

- `log` (10 mijë regjistra të strukturuar): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (kursim 59.4%), `json` 1.76 MiB (kursim 80.5%)
- `mesh` (25 mijë trekëndësha 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (kursim 40.0%), `json` 7.47 MiB (kursim 86.6%)
- `minecraft_savedata`（500 profila lojtarësh të mbivendosura）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（kursim 72.0%），`json` 1.64 MiB（kursim 90.0%）
- `mk48`（1 mijë përditësime entitetesh）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（kursim 52.2%），`json` 9.21 MiB（kursim 90.9%）
