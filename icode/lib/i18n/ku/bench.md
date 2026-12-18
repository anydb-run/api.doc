Li ser bingeha çar komên daneyan ên [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`、`mesh`、`minecraft_savedata`、`mk48`), di ser astên Native (Apple M2 Max) û Wasm-GC (moonrun release) de, `icode` bi `moonbitlang/protobuf` a fermî û koda standard a `@json` re tê berawirdkirin:

- Li gorî `moonbitlang/protobuf`: di du armancan de, zêdebûna navgîniya geometrîk a hilberîna serialîzasyonê 16.5x, ya deserialîzasyonê 10.8x, û mezinahiya bingehîn 57.5% kêm bûye
- Li gorî `core/json`: di du armancan de, zêdebûna navgîniya geometrîk a hilberîna serialîzasyonê 23.6x, ya deserialîzasyonê 28.8x, û mezinahiya bingehîn 87.6% kêm bûye

![Berawirdkirina hilberîna serialîzasyon û deserialîzasyonê ya MoonBit (Native û Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![Berawirdkirina mezinahiya kodkirinê ya MoonBit (icode、moonbitlang/protobuf、JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Li gorî `moonbitlang/protobuf` zêdebûna navgîniya geometrîk a hilberînê: serialîzasyon 31.0x, deserialîzasyon 8.9x
- Li gorî `core/json` zêdebûna navgîniya geometrîk a hilberînê: serialîzasyon 33.1x, deserialîzasyon 26.7x

- `log` (10 hezar logên avahîdar): hilberîna serialîzasyonê `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; hilberîna deserialîzasyonê `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 hezar sêgoşeyên 3D): hilberîna serialîzasyonê `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; hilberîna deserialîzasyonê `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 profîlên lîstikvanên qatkirî): hilberîna serialîzasyonê `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; hilberîna deserialîzasyonê `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 hezar nûvekirinên entîteyan): hilberîna serialîzasyonê `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; hilberîna deserialîzasyonê `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Li gorî `moonbitlang/protobuf` zêdebûna navgîniya geometrîk a hilberînê: serialîzasyon 8.8x, deserialîzasyon 13.0x
- Li gorî `core/json` zêdebûna navgîniya geometrîk a hilberînê: serialîzasyon 16.8x, deserialîzasyon 31.1x

- `log` (10 hezar logên avahîdar): hilberîna serialîzasyonê `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; hilberîna deserialîzasyonê `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 hezar sêgoşeyên 3D): hilberîna serialîzasyonê `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; hilberîna deserialîzasyonê `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 profîlên lîstikvanên qatkirî): hilberîna serialîzasyonê `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; hilberîna deserialîzasyonê `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 hezar nûvekirinên entîteyan): hilberîna serialîzasyonê `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; hilberîna deserialîzasyonê `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Mezinahiya kodkirinê û kurtasiya diyarker

- `log` (10 hezar tomarkirên avahîdar): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (%59.4 hat xilas kirin), `json` 1.76 MiB (%80.5 hat xilas kirin)
- `mesh` (25 hezar sêgoşeyên 3D): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (%40.0 hat xilas kirin), `json` 7.47 MiB (%86.6 hat xilas kirin)
- `minecraft_savedata` (500 profîlên lîstikvanên dorpêçî): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (72.0% kêmkirin), `json` 1.64 MiB (90.0% kêmkirin)
- `mk48`（Nûvekirina 1 hezar entîteyan）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% teserûf），`json` 9.21 MiB（90.9% teserûf）
