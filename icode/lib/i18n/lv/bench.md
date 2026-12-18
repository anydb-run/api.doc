Pamatojoties uz četriem datu kopiem no [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), platformās Native (Apple M2 Max) un Wasm-GC (moonrun release), salīdzinot `icode` ar oficiālo `moonbitlang/protobuf` un standarta bibliotēku `@json`:

- Salīdzinājumā ar `moonbitlang/protobuf`: abmērķu sērijveidošanas ģeometriskā vidējā caurlaides spēja palielinājusies 16,5×, atsērijveidošana — 10,8×, sākotnējais apjoms samazināts par 57,5%
- Salīdzinājumā ar `core/json`: abmērķu sērijveidošanas ģeometriskā vidējā caurlaides spēja palielinājusies 23,6×, atsērijveidošana — 28,8×, sākotnējais apjoms samazināts par 87,6%

![MoonBit sērijveidošanas un atsērijveidošanas caurlaides spējas salīdzinājums (Native un Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodējuma apjoma salīdzinājums (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Salīdzinājumā ar `moonbitlang/protobuf` ģeometriskā vidējā caurlaides spējas palielinājums: sērijveidošana — 31,0×, atsērijveidošana — 8,9×
- Salīdzinājumā ar `core/json` ģeometriskā vidējā caurlaides spējas palielinājums: sērijveidošana — 33,1×, atsērijveidošana — 26,7×

- `log` (10 000 strukturētu žurnāla ierakstu): sērijveidošanas caurlaides spēja — `icode` 2,34 tūkst. ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; atsērijveidošanas caurlaides spēja — `icode` 1,84 tūkst. ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 000 3D trijstūru): sērijveidošanas caurlaides spēja — `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; atsērijveidošanas caurlaides spēja — `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 ieliktie spēlētāja profili): sērijveidošanas caurlaides spēja — `icode` 2,96 tūkst. ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; atsērijveidošanas caurlaides spēja — `icode` 1,95 tūkst. ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 000 entīciju atjauninājumi): sērijveidošanas caurlaides spēja — `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; atsērijveidošanas caurlaides spēja — `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Salīdzinājumā ar `moonbitlang/protobuf` ģeometriskā vidējā caurlaides spējas palielinājums: sērijveidošana — 8,8×, atsērijveidošana — 13,0×
- Salīdzinājumā ar `core/json` ģeometriskā vidējā caurlaides spējas palielinājums: sērijveidošana — 16,8×, atsērijveidošana — 31,1×

- `log` (10 000 strukturētu žurnāla ierakstu): sērijveidošanas caurlaides spēja — `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; atsērijveidošanas caurlaides spēja — `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 000 3D trijstūru): sērijveidošanas caurlaides spēja — `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; atsērijveidošanas caurlaides spēja — `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 ieliktie spēlētāja profili): sērijveidošanas caurlaides spēja — `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; atsērijveidošanas caurlaides spēja — `icode` 2,00 tūkst. ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 000 entīciju atjauninājumi): sērijveidošanas caurlaides spēja — `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; atsērijveidošanas caurlaides spēja — `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kodējuma apjoms un deterministiskais kopsavilkums

- `log` (10 000 strukturētu žurnāla ierakstu): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (ietaupījums 59.4%), `json` 1.76 MiB (ietaupījums 80.5%)
- `mesh` (25 000 3D trijstūru): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (ietaupījums 40.0%), `json` 7.47 MiB (ietaupījums 86.6%)
- `minecraft_savedata` (500 iekļauti spēlētāju profili): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (taupība 72.0%), `json` 1.64 MiB (taupība 90.0%)
- `mk48` (1000 vienību atjaunojumi): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (ietaupīts 52,2%), `json` 9,21 MiB (ietaupīts 90,9%)
