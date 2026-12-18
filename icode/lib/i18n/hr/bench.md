Na temelju četiriju skupova podataka iz [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata` i `mk48`), u okruženjima Native (Apple M2 Max) i Wasm-GC (moonrun release), uspoređujemo `icode` s službenim `moonbitlang/protobuf` te standardnom bibliotekom `@json`:

- U odnosu na `moonbitlang/protobuf`: geometrijski prosjek protoka za dvostruko ciljanu serializaciju povećan je 16,5x, za deserializaciju 10,8x; izvorna veličina smanjena je za 57,5%
- U odnosu na `core/json`: geometrijski prosjek protoka za dvostruko ciljanu serializaciju povećan je 23,6x, za deserializaciju 28,8x; izvorna veličina smanjena je za 87,6%

![Usporedba protoka serializacije i deserializacije u MoonBitu (Native i Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Usporedba veličine kodiranja u MoonBitu (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Povećanje geometrijskog prosjeka protoka u odnosu na `moonbitlang/protobuf`: serializacija 31,0x, deserializacija 8,9x
- Povećanje geometrijskog prosjeka protoka u odnosu na `core/json`: serializacija 33,1x, deserializacija 26,7x

- `log` (10 000 strukturiranih zapisa): protok serializacije `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; protok deserializacije `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 3D trokuta): protok serializacije `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; protok deserializacije `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 ugniježđenih profila igrača): protok serializacije `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; protok deserializacije `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 ažuriranja entiteta): protok serializacije `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; protok deserializacije `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Povećanje geometrijskog prosjeka protoka u odnosu na `moonbitlang/protobuf`: serializacija 8,8x, deserializacija 13,0x
- Povećanje geometrijskog prosjeka protoka u odnosu na `core/json`: serializacija 16,8x, deserializacija 31,1x

- `log` (10 000 strukturiranih zapisa): protok serializacije `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; protok deserializacije `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 3D trokuta): protok serializacije `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; protok deserializacije `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 ugniježđenih profila igrača): protok serializacije `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; protok deserializacije `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 ažuriranja entiteta): protok serializacije `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; protok deserializacije `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Veličina kodiranja i deterministički sažeci

- `log` (10 tisuća strukturiranih zapisa u dnevniku): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (ušteda 59,4%), `json` 1,76 MiB (ušteda 80,5%)
- `mesh` (25 tisuća 3D trokuta): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (ušteda 40,0%), `json` 7,47 MiB (ušteda 86,6%)
- `minecraft_savedata`（500 umetnutih profila igrača）：`icode` 168,1 KiB（172 086 B, fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599,2 KiB（ušteda 72,0 %），`json` 1,64 MiB（ušteda 90,0 %）
- `mk48`（1 000 ažuriranja entiteta）：`icode` 856,1 KiB（876 601 B, fnv64 `379d8bf345a2631c`），`protobuf` 1,75 MiB（ušteda 52,2 %），`json` 9,21 MiB（ušteda 90,9 %）
