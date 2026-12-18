Remiantis [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) keturiomis duomenų rinkinių grupėmis (`log`, `mesh`, `minecraft_savedata`, `mk48`), Native (Apple M2 Max) ir Wasm-GC (moonrun release) aplinkose palygintas `icode` su oficialiu `moonbitlang/protobuf` bei standartinės bibliotekos `@json`:

- Palyginti su `moonbitlang/protobuf`: dviejų tikslų serijavimo geometrinis vidutinis pralaidumas padidėjo 16,5 karto, deserializavimo – 10,8 karto, bruto duomenų tūris sumažėjo 57,5 %
- Palyginti su `core/json`: dviejų tikslų serijavimo geometrinis vidutinis pralaidumas padidėjo 23,6 karto, deserializavimo – 28,8 karto, bruto duomenų tūris sumažėjo 87,6 %

![MoonBit serijavimo ir deserializavimo pralaidumo palyginimas (Native ir Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit kodavimo dydžio palyginimas (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Palyginti su `moonbitlang/protobuf` geometrinis vidutinis pralaidumas padidėjo: serijavimas – 31,0 karto, deserializavimas – 8,9 karto
- Palyginti su `core/json` geometrinis vidutinis pralaidumas padidėjo: serijavimas – 33,1 karto, deserializavimas – 26,7 karto

- `log` (10 tūkst. struktūruotų žurnalo įrašų): serijavimo pralaidumas – `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; deserializavimo pralaidumas – `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25 tūkst. 3D trikampių): serijavimo pralaidumas – `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; deserializavimo pralaidumas – `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 įdėtų žaidėjų profilių): serijavimo pralaidumas – `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; deserializavimo pralaidumas – `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1 tūkst. esybių atnaujinimų): serijavimo pralaidumas – `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; deserializavimo pralaidumas – `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Palyginti su `moonbitlang/protobuf` geometrinis vidutinis pralaidumas padidėjo: serijavimas – 8,8 karto, deserializavimas – 13,0 karto
- Palyginti su `core/json` geometrinis vidutinis pralaidumas padidėjo: serijavimas – 16,8 karto, deserializavimas – 31,1 karto

- `log` (10 tūkst. struktūruotų žurnalo įrašų): serijavimo pralaidumas – `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; deserializavimo pralaidumas – `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25 tūkst. 3D trikampių): serijavimo pralaidumas – `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; deserializavimo pralaidumas – `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 įdėtų žaidėjų profilių): serijavimo pralaidumas – `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; deserializavimo pralaidumas – `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1 tūkst. esybių atnaujinimų): serijavimo pralaidumas – `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; deserializavimo pralaidumas – `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kodavimo dydis ir deterministinė santrauka

- `log` (10 tūkst. struktūruotų žurnalo įrašų): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (sutaupyta 59,4 %), `json` 1,76 MiB (sutaupyta 80,5 %)
- `mesh` (25 tūkst. 3D trikampių): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (sutaupyta 40,0 %), `json` 7,47 MiB (sutaupyta 86,6 %)
- `minecraft_savedata` (500 įdėtų žaidėjų profilių): `icode` 168,1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599,2 KiB (sutaupyta 72,0 %), `json` 1,64 MiB (sutaupyta 90,0 %)
- `mk48` (1 tūkst. esybių atnaujinimų): `icode` 856,1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1,75 MiB (sutaupyta 52,2 %), `json` 9,21 MiB (sutaupyta 90,9 %)
