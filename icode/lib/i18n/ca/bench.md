A partir dels quatre conjunts de dades de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), sota Native (Apple M2 Max) i Wasm-GC (moonrun release), es compara `icode` amb `moonbitlang/protobuf` oficial i la biblioteca estàndard `@json`:

- Respecte a `moonbitlang/protobuf`: el rendiment mitjà geomètric de la serialització en ambdues plataformes augmenta 16,5x, el de la deserialització 10,8x i el volum original es redueix un 57,5%
- Respecte a `core/json`: el rendiment mitjà geomètric de la serialització en ambdues plataformes augmenta 23,6x, el de la deserialització 28,8x i el volum original es redueix un 87,6%

![Comparativa del rendiment de serialització i deserialització de MoonBit (Native i Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Comparació del volum de codificació de MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Augment del rendiment mitjà geomètric respecte a `moonbitlang/protobuf`: serialització 31,0x, deserialització 8,9x
- Augment del rendiment mitjà geomètric respecte a `core/json`: serialització 33,1x, deserialització 26,7x

- `log` (10.000 registres estructurats): rendiment de serialització `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; rendiment de deserialització `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 triangles 3D): rendiment de serialització `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; rendiment de deserialització `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 perfils de jugador niuats): rendiment de serialització `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; rendiment de deserialització `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 actualitzacions d'entitats): rendiment de serialització `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; rendiment de deserialització `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Augment del rendiment mitjà geomètric respecte a `moonbitlang/protobuf`: serialització 8,8x, deserialització 13,0x
- Augment del rendiment mitjà geomètric respecte a `core/json`: serialització 16,8x, deserialització 31,1x

- `log` (10.000 registres estructurats): rendiment de serialització `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; rendiment de deserialització `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 triangles 3D): rendiment de serialització `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; rendiment de deserialització `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 perfils de jugador niuats): rendiment de serialització `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; rendiment de deserialització `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 actualitzacions d'entitats): rendiment de serialització `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; rendiment de deserialització `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Volum de codificació i resums deterministes

- `log` (10.000 registres estructurats): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (estalvi del 59,4%), `json` 1,76 MiB (estalvi del 80,5%)
- `mesh` (25.000 triangles 3D): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (estalvi del 40,0%), `json` 7,47 MiB (estalvi del 86,6%)
- `minecraft_savedata` (500 perfils de jugador anidlat): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (estalvi del 72,0 %), `json` 1,64 MiB (estalvi del 90,0 %)
- `mk48` (1.000 actualitzacions d'entitats): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (estalvi del 52,2 %), `json` 9,21 MiB (estalvi del 90,9 %)
