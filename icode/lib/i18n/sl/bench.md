Na podlagi štirih zbirk podatkov iz [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), v okoljih Native (Apple M2 Max) in Wasm-GC (moonrun release) primerjava `icode` z uradnim `moonbitlang/protobuf` ter standardno knjižnico `@json`:

- V primerjavi z `moonbitlang/protobuf`: geometrijsko povprečje pretoka serializacije za oba cilja se je povečalo za 16,5-krat, deserializacije za 10,8-krat, izvorna velikost pa se je zmanjšala za 57,5 %
- V primerjavi z `core/json`: geometrijsko povprečje pretoka serializacije za oba cilja se je povečalo za 23,6-krat, deserializacije za 28,8-krat, izvorna velikost pa se je zmanjšala za 87,6 %

![Primerjava pretoka serializacije in deserializacije v MoonBitu (Native in Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Primerjava velikosti kodiranja v MoonBitu (icode, moonbitlang/protobuf in JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Povečanje geometrijsko povprečnega pretoka v primerjavi z `moonbitlang/protobuf`: serializacija 31,0-krat, deserializacija 8,9-krat
- Povečanje geometrijsko povprečnega pretoka v primerjavi z `core/json`: serializacija 33,1-krat, deserializacija 26,7-krat

- `log` (10.000 strukturiranih dnevniških vnosov): pretok serializacije `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; pretok deserializacije `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 trikotnikov 3D): pretok serializacije `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; pretok deserializacije `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 gnezdenih igralčevih profilov): pretok serializacije `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; pretok deserializacije `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 posodobitev entitet): pretok serializacije `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; pretok deserializacije `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Povečanje geometrijsko povprečnega pretoka v primerjavi z `moonbitlang/protobuf`: serializacija 8,8-krat, deserializacija 13,0-krat
- Povečanje geometrijsko povprečnega pretoka v primerjavi z `core/json`: serializacija 16,8-krat, deserializacija 31,1-krat

- `log` (10.000 strukturiranih dnevniških vnosov): pretok serializacije `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; pretok deserializacije `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 trikotnikov 3D): pretok serializacije `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; pretok deserializacije `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 gnezdenih igralčevih profilov): pretok serializacije `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; pretok deserializacije `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 posodobitev entitet): pretok serializacije `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; pretok deserializacije `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Velikost kodiranja in deterministični povzetki

- `log` (10 tisoč strukturiranih dnevniških zapisov): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (prihranek 59,4 %), `json` 1,76 MiB (prihranek 80,5 %)
- `mesh` (25 tisoč 3D trikotnikov): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (prihranek 40,0 %), `json` 7,47 MiB (prihranek 86,6 %)
- `minecraft_savedata` (500 vgnezdenih profilov igralcev): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (prihranek 72,0 %), `json` 1,64 MiB (prihranek 90,0 %)
- `mk48` (1000 posodobitev entitet): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (prihranek 52,2 %), `json` 9,21 MiB (prihranek 90,9 %)
