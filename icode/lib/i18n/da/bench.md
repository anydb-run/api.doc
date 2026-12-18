Basert på de fire datasets i [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), sammenlignes `icode` med den officielle `moonbitlang/protobuf` samt standardbiblioteket `@json` under Native (Apple M2 Max) og Wasm-GC (moonrun release):

- Sammenlignet med `moonbitlang/protobuf`: for begge mål – den geometriske gennemsnitlige gennemstrømning for serialisering steg med 16,5x, for deserialisering med 10,8x; oprindelig størrelse reduceret med 57,5%
- Sammenlignet med `core/json`: for begge mål – den geometriske gennemsnitlige gennemstrømning for serialisering steg med 23,6x, for deserialisering med 28,8x; oprindelig størrelse reduceret med 87,6%

![MoonBit – sammenligning af serialiserings- og deserialiseringsgennemstrømning (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Sammenligning af MoonBits kodede størrelser (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Geometrisk gennemsnitlig gennemstrømningsstigning sammenlignet med `moonbitlang/protobuf`: serialisering 31,0x, deserialisering 8,9x
- Geometrisk gennemsnitlig gennemstrømningsstigning sammenlignet med `core/json`: serialisering 33,1x, deserialisering 26,7x

- `log` (10.000 strukturerede logposter): serialiseringsgennemstrømning `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; deserialiseringsgennemstrømning `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 3D-trekanter): serialiseringsgennemstrømning `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; deserialiseringsgennemstrømning `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 indlejrede spillerprofiler): serialiseringsgennemstrømning `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; deserialiseringsgennemstrømning `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 entitetsopdateringer): serialiseringsgennemstrømning `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; deserialiseringsgennemstrømning `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Geometrisk gennemsnitlig gennemstrømningsstigning sammenlignet med `moonbitlang/protobuf`: serialisering 8,8x, deserialisering 13,0x
- Geometrisk gennemsnitlig gennemstrømningsstigning sammenlignet med `core/json`: serialisering 16,8x, deserialisering 31,1x

- `log` (10.000 strukturerede logposter): serialiseringsgennemstrømning `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; deserialiseringsgennemstrømning `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 3D-trekanter): serialiseringsgennemstrømning `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; deserialiseringsgennemstrømning `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 indlejrede spillerprofiler): serialiseringsgennemstrømning `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; deserialiseringsgennemstrømning `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 entitetsopdateringer): serialiseringsgennemstrømning `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; deserialiseringsgennemstrømning `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kodede størrelser og deterministiske summer

- `log` (10.000 strukturerede logposter): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (59,4 % besparelse), `json` 1,76 MiB (80,5 % besparelse)
- `mesh` (25.000 3D-trekanter): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (40,0 % besparelse), `json` 7,47 MiB (86,6 % besparelse)
- `minecraft_savedata` (500 indlejrede spillerprofiler): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (besparelse på 72,0%), `json` 1,64 MiB (besparelse på 90,0%)
- `mk48` (1.000 entitetsopdateringer): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (besparelse på 52,2%), `json` 9,21 MiB (besparelse på 90,9%)
