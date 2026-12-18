Op basis van de vier datasets uit [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`) worden in Native (Apple M2 Max) en Wasm-GC (moonrun release) `icode` vergeleken met de officiële `moonbitlang/protobuf` en de standaardbibliotheek `@json`:

- Vergeleken met `moonbitlang/protobuf`: geometrisch gemiddelde doorvoer voor serialisatie (beide targets) 16,5x hoger, deserialisatie 10,8x hoger, oorspronkelijk volume 57,5% kleiner
- Vergeleken met `core/json`: geometrisch gemiddelde doorvoer voor serialisatie (beide targets) 23,6x hoger, deserialisatie 28,8x hoger, oorspronkelijk volume 87,6% kleiner

![Vergelijking van de doorvoer van serialisatie en deserialisatie van MoonBit (Native en Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Vergelijking van de coderingsgrootte van MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Geometrisch gemiddelde doorvoerverbetering ten opzichte van `moonbitlang/protobuf`: serialisatie 31,0x, deserialisatie 8,9x
- Geometrisch gemiddelde doorvoerverbetering ten opzichte van `core/json`: serialisatie 33,1x, deserialisatie 26,7x

- `log` (10.000 gestructureerde logberichten): serialisatiedoorvoer `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; deserialisatiedoorvoer `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 3D-driehoeken): serialisatiedoorvoer `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; deserialisatiedoorvoer `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 geneste spelersprofielen): serialisatiedoorvoer `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; deserialisatiedoorvoer `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 entiteitsupdates): serialisatiedoorvoer `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; deserialisatiedoorvoer `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Geometrisch gemiddelde doorvoerverbetering ten opzichte van `moonbitlang/protobuf`: serialisatie 8,8x, deserialisatie 13,0x
- Geometrisch gemiddelde doorvoerverbetering ten opzichte van `core/json`: serialisatie 16,8x, deserialisatie 31,1x

- `log` (10.000 gestructureerde logberichten): serialisatiedoorvoer `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; deserialisatiedoorvoer `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 3D-driehoeken): serialisatiedoorvoer `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; deserialisatiedoorvoer `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 geneste spelersprofielen): serialisatiedoorvoer `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; deserialisatiedoorvoer `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 entiteitsupdates): serialisatiedoorvoer `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; deserialisatiedoorvoer `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Codeergrootte en deterministische samenvatting

- `log` (10.000 gestructureerde logberichten): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (besparing 59,4%), `json` 1,76 MiB (besparing 80,5%)
- `mesh` (25.000 3D-driehoeken): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (besparing 40,0%), `json` 7,47 MiB (besparing 86,6%)
- `minecraft_savedata` (500 geneste spelersprofielen): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (bespaart 72,0%), `json` 1,64 MiB (bespaart 90,0%)
- `mk48` (1000 entiteitsupdates): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (bespaart 52,2%), `json` 9,21 MiB (bespaart 90,9%)
