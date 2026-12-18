На основі чотирьох наборів даних із [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`) у середовищах Native (Apple M2 Max) і Wasm-GC (moonrun release) порівняно `icode` з офіційним `moonbitlang/protobuf` та стандартною бібліотекою `@json`:

- Порівняно з `moonbitlang/protobuf`: геометричне середнє зростання пропускної здатності серіалізації для обох цілей — 16.5x, десеріалізації — 10.8x, початковий обсяг зменшився на 57.5%
- Порівняно з `core/json`: геометричне середнє зростання пропускної здатності серіалізації для обох цілей — 23.6x, десеріалізації — 28.8x, початковий обсяг зменшився на 87.6%

![Порівняння пропускної здатності серіалізації та десеріалізації MoonBit (Native і Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Порівняння обсягу кодування MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Порівняно з `moonbitlang/protobuf`, геометричне середнє зростання пропускної здатності: серіалізація — 31.0x, десеріалізація — 8.9x
- Порівняно з `core/json`, геометричне середнє зростання пропускної здатності: серіалізація — 33.1x, десеріалізація — 26.7x

- `log` (10 тис. структурованих записів журналу): пропускна здатність серіалізації — `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; пропускна здатність десеріалізації — `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 тис. 3D-трикутників): пропускна здатність серіалізації — `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; пропускна здатність десеріалізації — `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 вкладених профілів гравців): пропускна здатність серіалізації — `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; пропускна здатність десеріалізації — `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 тис. оновлень сутностей): пропускна здатність серіалізації — `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; пропускна здатність десеріалізації — `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Порівняно з `moonbitlang/protobuf`, геометричне середнє зростання пропускної здатності: серіалізація — 8.8x, десеріалізація — 13.0x
- Порівняно з `core/json`, геометричне середнє зростання пропускної здатності: серіалізація — 16.8x, десеріалізація — 31.1x

- `log` (10 тис. структурованих записів журналу): пропускна здатність серіалізації — `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; пропускна здатність десеріалізації — `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 тис. 3D-трикутників): пропускна здатність серіалізації — `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; пропускна здатність десеріалізації — `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 вкладених профілів гравців): пропускна здатність серіалізації — `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; пропускна здатність десеріалізації — `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 тис. оновлень сутностей): пропускна здатність серіалізації — `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; пропускна здатність десеріалізації — `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Обсяг кодування та детерміноване зведення

- `log` (10 тис. структурованих записів журналу): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (економія 59,4%), `json` 1,76 MiB (економія 80,5%)
- `mesh` (25 тис. 3D-трикутників): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (економія 40,0%), `json` 7,47 MiB (економія 86,6%)
- `minecraft_savedata`（500 вкладених профілів гравців）: `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (економія 72.0%), `json` 1.64 MiB (економія 90.0%)
- `mk48` (1 тисяча оновлень сутностей): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (економія 52.2%), `json` 9.21 MiB (економія 90.9%)
