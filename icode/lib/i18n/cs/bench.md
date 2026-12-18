Na základě čtyř sad dat z [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`) porovnáváme `icode` s oficiální knihovnou `moonbitlang/protobuf` a standardní knihovnou `@json` v prostředích Native (Apple M2 Max) a Wasm-GC (moonrun release):

- Oproti `moonbitlang/protobuf`: geometrický průměr propustnosti serializace u obou cílů vzrostl 16,5×, deserializace 10,8×, původní velikost se snížila o 57,5 %
- Oproti `core/json`: geometrický průměr propustnosti serializace u obou cílů vzrostl 23,6×, deserializace 28,8×, původní velikost se snížila o 87,6 %

![Porovnání propustnosti serializace a deserializace v MoonBit (Native a Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Porovnání objemu kódování v MoonBitu (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Zvýšení geometrického průměru propustnosti oproti `moonbitlang/protobuf`: serializace 31,0×, deserializace 8,9×
- Zvýšení geometrického průměru propustnosti oproti `core/json`: serializace 33,1×, deserializace 26,7×

- `log` (10 000 strukturovaných záznamů): propustnost serializace `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; propustnost deserializace `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 trojúhelníků ve 3D): propustnost serializace `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; propustnost deserializace `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 vnořených hráčských profilů): propustnost serializace `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; propustnost deserializace `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 aktualizací entit): propustnost serializace `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; propustnost deserializace `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Zvýšení geometrického průměru propustnosti oproti `moonbitlang/protobuf`: serializace 8,8×, deserializace 13,0×
- Zvýšení geometrického průměru propustnosti oproti `core/json`: serializace 16,8×, deserializace 31,1×

- `log` (10 000 strukturovaných záznamů): propustnost serializace `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; propustnost deserializace `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 trojúhelníků ve 3D): propustnost serializace `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; propustnost deserializace `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 vnořených hráčských profilů): propustnost serializace `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; propustnost deserializace `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 aktualizací entit): propustnost serializace `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; propustnost deserializace `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Objem kódování a deterministické souhrny

- `log` (10 000 strukturovaných záznamů): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (úspora 59,4 %), `json` 1,76 MiB (úspora 80,5 %)
- `mesh` (25 000 trojúhelníků ve 3D): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (úspora 40,0 %), `json` 7,47 MiB (úspora 86,6 %)
- `minecraft_savedata` (500 vnořených hráčských profilů): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (úspora 72,0%), `json` 1,64 MiB (úspora 90,0%)
- `mk48` (1 tisíc aktualizací entit): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (úspora 52,2%), `json` 9,21 MiB (úspora 90,9%)
