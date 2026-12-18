Miðað við fjögur gagnasöfn frá [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), á Native (Apple M2 Max) og Wasm-GC (moonrun release) er `icode` borin saman við opna `moonbitlang/protobuf` og staðlaða `@json`:

- Miðað við `moonbitlang/protobuf`: ríkitíðumaltíð flæði rásunar fyrir bæði markmiðin aukist um 16,5-föld, endurrásun um 10,8-föld, upprunaleg stærð minnkað um 57,5%
- Miðað við `core/json`: ríkitíðumaltíð flæði rásunar fyrir bæði markmiðin aukist um 23,6-föld, endurrásun um 28,8-föld, upprunaleg stærð minnkað um 87,6%

![Samanburður á rásun- og endurrásunflæði MoonBit (Native og Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Samanburður á kóðunarstærð MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Miðað við `moonbitlang/protobuf`, ríkitíðumaltíð flæði aukist: rásun 31,0-föld, endurrásun 8,9-föld
- Miðað við `core/json`, ríkitíðumaltíð flæði aukist: rásun 33,1-föld, endurrásun 26,7-föld

- `log` (10.000 skipulegðar skrár): rásunflæði `icode` 2,34k aðgerðir/s / `protobuf` 56,3 aðgerðir/s / `json` 106 aðgerðir/s; endurrásunflæði `icode` 1,84k aðgerðir/s / `protobuf` 187 aðgerðir/s / `json` 81,9 aðgerðir/s
- `mesh` (25.000 þrívíddarþríhyrningar): rásunflæði `icode` 749 aðgerðir/s / `protobuf` 38,8 aðgerðir/s / `json` 17,4 aðgerðir/s; endurrásunflæði `icode` 823 aðgerðir/s / `protobuf` 80,1 aðgerðir/s / `json` 20,0 aðgerðir/s
- `minecraft_savedata` (500 innfelldir leikmannaskrár): rásunflæði `icode` 2,96k aðgerðir/s / `protobuf` 64,8 aðgerðir/s / `json` 97,2 aðgerðir/s; endurrásunflæði `icode` 1,95k aðgerðir/s / `protobuf` 189 aðgerðir/s / `json` 79,5 aðgerðir/s
- `mk48` (1.000 uppfærslur á einingum): rásunflæði `icode` 657 aðgerðir/s / `protobuf` 26,2 aðgerðir/s / `json` 15,8 aðgerðir/s; endurrásunflæði `icode` 311 aðgerðir/s / `protobuf` 51,7 aðgerðir/s / `json` 13,9 aðgerðir/s

### Wasm-GC (moonrun · release)

- Miðað við `moonbitlang/protobuf`, ríkitíðumaltíð flæði aukist: rásun 8,8-föld, endurrásun 13,0-föld
- Miðað við `core/json`, ríkitíðumaltíð flæði aukist: rásun 16,8-föld, endurrásun 31,1-föld

- `log` (10.000 skipulegðar skrár): rásunflæði `icode` 673 aðgerðir/s / `protobuf` 63,9 aðgerðir/s / `json` 80,5 aðgerðir/s; endurrásunflæði `icode` 962 aðgerðir/s / `protobuf` 109 aðgerðir/s / `json` 64,5 aðgerðir/s
- `mesh` (25.000 þrívíddarþríhyrningar): rásunflæði `icode` 346 aðgerðir/s / `protobuf` 54,3 aðgerðir/s / `json` 11,9 aðgerðir/s; endurrásunflæði `icode` 551 aðgerðir/s / `protobuf` 39,9 aðgerðir/s / `json` 12,0 aðgerðir/s
- `minecraft_savedata` (500 innfelldir leikmannaskrár): rásunflæði `icode` 900 aðgerðir/s / `protobuf` 81,2 aðgerðir/s / `json` 81,0 aðgerðir/s; endurrásunflæði `icode` 2,00k aðgerðir/s / `protobuf` 101 aðgerðir/s / `json` 57,5 aðgerðir/s
- `mk48` (1.000 uppfærslur á einingum): rásunflæði `icode` 253 aðgerðir/s / `protobuf` 31,2 aðgerðir/s / `json` 8,7 aðgerðir/s; endurrásunflæði `icode` 309 aðgerðir/s / `protobuf` 25,8 aðgerðir/s / `json` 7,9 aðgerðir/s

### Kóðunarstærð og ákvæmt yfirlit

- `log` (10.000 skipulögð skrár): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (59,4% sparnaður), `json` 1,76 MiB (80,5% sparnaður)
- `mesh` (25.000 3D þríhyrningar): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (40,0% sparnaður), `json` 7,47 MiB (86,6% sparnaður)
- `minecraft_savedata` (500 innfelldar spilarambar): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (sparnaður 72.0%), `json` 1.64 MiB (sparnaður 90.0%)
- `mk48` (1.000 uppfærslur á verum): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (sparnaður 52.2%), `json` 9.21 MiB (sparnaður 90.9%)
