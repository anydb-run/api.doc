Batay sa apat na data set mula sa [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), sa ilalim ng Native (Apple M2 Max) at Wasm-GC (moonrun release), ikinumpara ang `icode` sa opisyal na `moonbitlang/protobuf` at sa standard library na `@json`:

- Kumpara sa `moonbitlang/protobuf`: ang geometric mean throughput ng dual-target serialization ay tumaas ng 16.5x, ang deserialization ay tumaas ng 10.8x, at ang raw size ay nabawasan ng 57.5%
- Kumpara sa `core/json`: ang geometric mean throughput ng dual-target serialization ay tumaas ng 23.6x, ang deserialization ay tumaas ng 28.8x, at ang raw size ay nabawasan ng 87.6%

![Paghahambing ng throughput ng serialization at deserialization ng MoonBit (Native at Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Paghahambing ng laki ng encoding ng MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Pagtaas ng geometric mean throughput kumpara sa `moonbitlang/protobuf`: serialization 31.0x, deserialization 8.9x
- Pagtaas ng geometric mean throughput kumpara sa `core/json`: serialization 33.1x, deserialization 26.7x

- `log` (10,000 structured log entries): serialization throughput `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; deserialization throughput `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 3D triangles): serialization throughput `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; deserialization throughput `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 nested player profiles): serialization throughput `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; deserialization throughput `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 entity updates): serialization throughput `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; deserialization throughput `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Pagtaas ng geometric mean throughput kumpara sa `moonbitlang/protobuf`: serialization 8.8x, deserialization 13.0x
- Pagtaas ng geometric mean throughput kumpara sa `core/json`: serialization 16.8x, deserialization 31.1x

- `log` (10,000 structured log entries): serialization throughput `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; deserialization throughput `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 3D triangles): serialization throughput `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; deserialization throughput `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 nested player profiles): serialization throughput `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; deserialization throughput `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 entity updates): serialization throughput `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; deserialization throughput `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Laki ng encoding at deterministic na buod

- `log` (10,000 na structured log entry): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (nakatipid ng 59.4%), `json` 1.76 MiB (nakatipid ng 80.5%)
- `mesh` (25,000 na 3D na triangle): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (nakatipid ng 40.0%), `json` 7.47 MiB (nakatipid ng 86.6%)
- `minecraft_savedata` (500 nested na profile ng manlalaro): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (nakakatipid ng 72.0%), `json` 1.64 MiB (nakakatipid ng 90.0%)
- `mk48`（1 libong update sa entity）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（nakatipid ng 52.2%），`json` 9.21 MiB（nakatipid ng 90.9%）
