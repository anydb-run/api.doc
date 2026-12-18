Basert på fire datasett fra [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), sammenlignes `icode` med den offisielle `moonbitlang/protobuf` og standardbiblioteket `@json` under Native (Apple M2 Max) og Wasm-GC (moonrun release):

- Sammenlignet med `moonbitlang/protobuf`: geometrisk gjennomsnittlig gjennomputt for serialisering over to mål økte med 16,5x, deserialisering økte med 10,8x, og originalvolumet ble redusert med 57,5 %
- Sammenlignet med `core/json`: geometrisk gjennomsnittlig gjennomputt for serialisering over to mål økte med 23,6x, deserialisering økte med 28,8x, og originalvolumet ble redusert med 87,6 %

![Gjennomputtssammenligning for MoonBit-serialisering og -deserialisering (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Sammenligning av kodingsstørrelse i MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Geometrisk gjennomsnittlig økning i gjennomputt sammenlignet med `moonbitlang/protobuf`: serialisering 31,0x, deserialisering 8,9x
- Geometrisk gjennomsnittlig økning i gjennomputt sammenlignet med `core/json`: serialisering 33,1x, deserialisering 26,7x

- `log` (10 000 strukturerte loggposter): serialiseringsgjennomputt `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; deserialiseringsgjennomputt `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 3D-trekanter): serialiseringsgjennomputt `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; deserialiseringsgjennomputt `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 nestede spillerprofiler): serialiseringsgjennomputt `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; deserialiseringsgjennomputt `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 entitetsoppdateringer): serialiseringsgjennomputt `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; deserialiseringsgjennomputt `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Geometrisk gjennomsnittlig økning i gjennomputt sammenlignet med `moonbitlang/protobuf`: serialisering 8,8x, deserialisering 13,0x
- Geometrisk gjennomsnittlig økning i gjennomputt sammenlignet med `core/json`: serialisering 16,8x, deserialisering 31,1x

- `log` (10 000 strukturerte loggposter): serialiseringsgjennomputt `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; deserialiseringsgjennomputt `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 3D-trekanter): serialiseringsgjennomputt `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; deserialiseringsgjennomputt `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 nestede spillerprofiler): serialiseringsgjennomputt `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; deserialiseringsgjennomputt `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 entitetsoppdateringer): serialiseringsgjennomputt `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; deserialiseringsgjennomputt `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kodingsstørrelse og deterministiske sammendrag

- `log` (10 000 strukturerte loggposter): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (besparelse 59,4 %), `json` 1,76 MiB (besparelse 80,5 %)
- `mesh` (25 000 3D-triangler): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (besparelse 40,0 %), `json` 7,47 MiB (besparelse 86,6 %)
- `minecraft_savedata`（500 innleirede spillerprofiler）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（besparelse 72.0%），`json` 1.64 MiB（besparelse 90.0%）
- `mk48`（1 000 entitetsoppdateringer）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（besparelse 52.2%），`json` 9.21 MiB（besparelse 90.9%）
