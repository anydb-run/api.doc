Surbaze de la kvar datumserioj de [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), sub Native (Apple M2 Max) kaj Wasm-GC (moonrun release), komparante `icode` kun la oficiala `moonbitlang/protobuf` kaj la standarda biblioteko `@json`:

- Kompare kun `moonbitlang/protobuf`: la geometria meza traktokapablo por ambaŭ celoj pliiĝis 16.5x por seriado kaj 10.8x por malseriado; la originala volumeno malpliiĝis je 57.5%
- Kompare kun `core/json`: la geometria meza traktokapablo por ambaŭ celoj pliiĝis 23.6x por seriado kaj 28.8x por malseriado; la originala volumeno malpliiĝis je 87.6%

![Komparo de MoonBit: seriad- kaj malseriad-traktokapablo (Native kaj Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Komparo de la kodada volumeno de MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Geometria meza traktokapabla pliiĝo kompare kun `moonbitlang/protobuf`: seriado 31.0x, malseriado 8.9x
- Geometria meza traktokapabla pliiĝo kompare kun `core/json`: seriado 33.1x, malseriado 26.7x

- `log` (10 000 strukturitaj registroj): seriad-traktokapablo `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; malseriad-traktokapablo `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 000 3D-trianguloj): seriad-traktokapablo `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; malseriad-traktokapablo `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 enmetitaj ludprofiloj): seriad-traktokapablo `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; malseriad-traktokapablo `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 000 entaktualigoj): seriad-traktokapablo `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; malseriad-traktokapablo `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Geometria meza traktokapabla pliiĝo kompare kun `moonbitlang/protobuf`: seriado 8.8x, malseriado 13.0x
- Geometria meza traktokapabla pliiĝo kompare kun `core/json`: seriado 16.8x, malseriado 31.1x

- `log` (10 000 strukturitaj registroj): seriad-traktokapablo `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; malseriad-traktokapablo `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 000 3D-trianguloj): seriad-traktokapablo `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; malseriad-traktokapablo `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 enmetitaj ludprofiloj): seriad-traktokapablo `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; malseriad-traktokapablo `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 000 entaktualigoj): seriad-traktokapablo `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; malseriad-traktokapablo `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Kodada volumeno kaj determinisma resumo

- `log` (10 000 strukturitaj protokoloj): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (ŝparo 59.4%), `json` 1.76 MiB (ŝparo 80.5%)
- `mesh` (25 000 3D-trianguloj): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (ŝparo 40.0%), `json` 7.47 MiB (ŝparo 86.6%)
- `minecraft_savedata`（500 enmetitaj profiloj de ludentoj）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（ŝparo 72.0%），`json` 1.64 MiB（ŝparo 90.0%）
- `mk48`（1 mil ĝisdatigoj de entoj）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（ŝparo 52.2%），`json` 9.21 MiB（ŝparo 90.9%）
