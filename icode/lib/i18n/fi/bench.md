[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) -projektin neljään tietojoukkoon perustuvassa vertailussa (`log`, `mesh`, `minecraft_savedata`, `mk48`) verrattiin `icode`-ratkaisua viralliseen `moonbitlang/protobuf`-kirjastoon ja standardikirjaston `@json`-ratkaisuun Native-ympäristössä (Apple M2 Max) ja Wasm-GC-ympäristössä (moonrun release):

- Suhteessa `moonbitlang/protobuf`: molempien kohteiden serialoinnin geometrisen keskiarvon läpäisykyky nousi 16,5-kertaiseksi, deserialoinnin 10,8-kertaiseksi, ja alkuperäinen koko pieneni 57,5 %
- Suhteessa `core/json`: molempien kohteiden serialoinnin geometrisen keskiarvon läpäisykyky nousi 23,6-kertaiseksi, deserialoinnin 28,8-kertaiseksi, ja alkuperäinen koko pieneni 87,6 %

![MoonBitin serialoinnin ja deserialoinnin läpäisykykyvertailu (Native ja Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBitin koodatun datan kokojen vertailu (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Suhteessa `moonbitlang/protobuf` geometrisen keskiarvon läpäisykyvyn parannus: serialointi 31,0-kertainen, deserialointi 8,9-kertainen
- Suhteessa `core/json` geometrisen keskiarvon läpäisykyvyn parannus: serialointi 33,1-kertainen, deserialointi 26,7-kertainen

- `log` (10 000 rakenteistettua lokimerkintää): serialoinnin läpäisykyky `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; deserialoinnin läpäisykyky `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 3D-kolmiota): serialoinnin läpäisykyky `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; deserialoinnin läpäisykyky `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 sisäkkäistä pelaajaprofiilia): serialoinnin läpäisykyky `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; deserialoinnin läpäisykyky `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 entiteettipäivitystä): serialoinnin läpäisykyky `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; deserialoinnin läpäisykyky `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Suhteessa `moonbitlang/protobuf` geometrisen keskiarvon läpäisykyvyn parannus: serialointi 8,8-kertainen, deserialointi 13,0-kertainen
- Suhteessa `core/json` geometrisen keskiarvon läpäisykyvyn parannus: serialointi 16,8-kertainen, deserialointi 31,1-kertainen

- `log` (10 000 rakenteistettua lokimerkintää): serialoinnin läpäisykyky `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; deserialoinnin läpäisykyky `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 3D-kolmiota): serialoinnin läpäisykyky `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; deserialoinnin läpäisykyky `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 sisäkkäistä pelaajaprofiilia): serialoinnin läpäisykyky `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; deserialoinnin läpäisykyky `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 entiteettipäivitystä): serialoinnin läpäisykyky `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; deserialoinnin läpäisykyky `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Koodatun datan koko ja deterministinen tiivistelmä

- `log` (10 000 strukturoitua lokimerkintää): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (säästö 59,4 %), `json` 1,76 MiB (säästö 80,5 %)
- `mesh` (25 000 3D-kolmiota): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (säästö 40,0 %), `json` 7,47 MiB (säästö 86,6 %)
- `minecraft_savedata` (500 sisäkkäistä pelaajaprofiilia): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (säästö 72,0 %), `json` 1,64 MiB (säästö 90,0 %)
- `mk48` (1 000 entiteettipäivitystä): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (säästö 52,2 %), `json` 9,21 MiB (säästö 90,9 %)
