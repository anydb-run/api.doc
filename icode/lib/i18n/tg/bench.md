Дар асоси чор маҷмӯи додаҳо аз [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), дар муҳити Native (Apple M2 Max) ва Wasm-GC (moonrun release), `icode` бо расмии `moonbitlang/protobuf` ва китобхонаи стандартии `@json` муқоиса шуд:

- Нисбат ба `moonbitlang/protobuf`: миёнаи геометрии ҳаҷми кори сериализатсия барои ҳар ду ҳадаф 16.5x, десериализатсия 10.8x афзуда, ҳаҷми аслӣ 57.5% коҳиш ёфт
- Нисбат ба `core/json`: миёнаи геометрии ҳаҷми кори сериализатсия барои ҳар ду ҳадаф 23.6x, десериализатсия 28.8x афзуда, ҳаҷми аслӣ 87.6% коҳиш ёфт

![Муқоисаи ҳаҷми кори сериализатсия ва десериализатсияи MoonBit (Native ва Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Муқоисаи ҳаҷми рамзгузории MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Афзоиши миёнаи геометрии ҳаҷми кор нисбат ба `moonbitlang/protobuf`: сериализатсия 31.0x, десериализатсия 8.9x
- Афзоиши миёнаи геометрии ҳаҷми кор нисбат ба `core/json`: сериализатсия 33.1x, десериализатсия 26.7x

- `log` (10 ҳазор сабти сохторӣ): ҳаҷми кори сериализатсия `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ҳаҷми кори десериализатсия `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 ҳазор сеҳкунҷаи 3D): ҳаҷми кори сериализатсия `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ҳаҷми кори десериализатсия `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 профили ҷойгиршудаи бозигарон): ҳаҷми кори сериализатсия `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ҳаҷми кори десериализатсия `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 ҳазор навсозии объектҳо): ҳаҷми кори сериализатсия `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ҳаҷмикори десериализатсия `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Афзоиши миёнаи геометрии ҳаҷми кор нисбат ба `moonbitlang/protobuf`: сериализатсия 8.8x, десериализатсия 13.0x
- Афзоиши миёнаи геометрии ҳаҷми кор нисбат ба `core/json`: сериализатсия 16.8x, десериализатсия 31.1x

- `log` (10 ҳазор сабти сохторӣ): ҳаҷми кори сериализатсия `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ҳаҷми кори десериализатсия `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 ҳазор сеҳкунҷаи 3D): ҳаҷми кори сериализатсия `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ҳаҷми кори десериализатсия `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 профили ҷойгиршудаи бозигарон): ҳаҷми кори сериализатсия `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ҳаҷми кори десериализатсия `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 ҳазор навсозии объектҳо): ҳаҷми кори сериализатсия `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ҳаҷми кори десериализатсия `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Ҳаҷми рамзгузорӣ ва хулосаи муайян

- `log` (10 ҳазор сабти сохторёфта): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% сарфа), `json` 1.76 MiB (80.5% сарфа)
- `mesh` (25 ҳазор сегонаи 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% сарфа), `json` 7.47 MiB (86.6% сарфа)
- `minecraft_savedata`（500 профили ҷойгиршудаи бозигарон）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（сарфа 72.0%），`json` 1.64 MiB（сарфа 90.0%）
- `mk48`（1 ҳазор навсозии объектҳо）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（сарфа 52.2%），`json` 9.21 MiB（сарфа 90.9%）
