Bunaithe ar na ceithre thacar sonraí ó [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), i gcás Native (Apple M2 Max) agus Wasm-GC (moonrun release), déantar comparáid idir `icode` agus `moonbitlang/protobuf` oifigiúil agus `@json` na leabharlann chaighdeánach:

- I gcomparáid le `moonbitlang/protobuf`: méadú 16.5x ar mheán geoiméadrach toradh seicheamhúcháin do dhá sprioc, méadú 10.8x ar dhísheicheamhú, agus laghdú 57.5% ar an toimhdí bunaidh
- I gcomparáid le `core/json`: méadú 23.6x ar mheán geoiméadrach toradh seicheamhúcháin do dhá sprioc, méadú 28.8x ar dhísheicheamhú, agus laghdú 87.6% ar an toimhdí bunaidh

![](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU) Comparáid ar thoradh seicheamhúcháin agus dísheicheamhúcháin MoonBit (Native agus Wasm-GC)

![Comparáid ar thoise cóidithe MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Méadú ar mheán geoiméadrach toradh i gcomparáid le `moonbitlang/protobuf`: seicheamhú 31.0x, dísheicheamhú 8.9x
- Méadú ar mheán geoiméadrach toradh i gcomparáid le `core/json`: seicheamhú 33.1x, dísheicheamhú 26.7x

- `log` (10 míle loga struchtúrtha): toradh seicheamhúcháin `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; toradh dísheicheamhúcháin `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 míle triantán 3D): toradh seicheamhúcháin `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; toradh dísheicheamhúcháin `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 próifíl imreora neadaithe): toradh seicheamhúcháin `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; toradh dísheicheamhúcháin `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 míle nuashonrú eintitis): toradh seicheamhúcháin `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; toradh dísheicheamhúcháin `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Méadú ar mheán geoiméadrach toradh i gcomparáid le `moonbitlang/protobuf`: seicheamhú 8.8x, dísheicheamhú 13.0x
- Méadú ar mheán geoiméadrach toradh i gcomparáid le `core/json`: seicheamhú 16.8x, dísheicheamhú 31.1x

- `log` (10 míle loga struchtúrtha): toradh seicheamhúcháin `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; toradh dísheicheamhúcháin `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 míle triantán 3D): toradh seicheamhúcháin `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; toradh dísheicheamhúcháin `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 próifíl imreora neadaithe): toradh seicheamhúcháin `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; toradh dísheicheamhúcháin `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 míle nuashonrú eintitis): toradh seicheamhúcháin `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; toradh dísheicheamhúcháin `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Toise cóidithe agus achoimre chinntitheach

- `log` (10,000 log struchtúrtha): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (sábháilte 59.4%), `json` 1.76 MiB (sábháilte 80.5%)
- `mesh` (25,000 triantán 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (sábháilte 40.0%), `json` 7.47 MiB (sábháilte 86.6%)
- `minecraft_savedata` (500 phróifíl imreora neadaithe): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (sábháil 72.0%), `json` 1.64 MiB (sábháil 90.0%)
- `mk48` (1,000 nuashonrú eintitis): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (sábháil 52.2%), `json` 9.21 MiB (sábháil 90.9%)
