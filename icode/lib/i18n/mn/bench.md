[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) дээр суурилсан дөрвөн өгөгдлийн багц (`log`, `mesh`, `minecraft_savedata`, `mk48`) дээр, Native (Apple M2 Max) болон Wasm-GC (moonrun release) орчинд `icode`-ийг албан ёсны `moonbitlang/protobuf` болон стандарт сангийн `@json`-тай харьцуулсан:

- `moonbitlang/protobuf`-тэй харьцуулахад: хоёр зорилтот сериалчлалтын геометр дундаж дамжуулалт 16.5x-ээр нэмэгдэж, десериалчлалт 10.8x-ээр нэмэгдэж, эхний хэмжээ 57.5%-ээр буурсан
- `core/json`-той харьцуулахад: хоёр зорилтот сериалчлалтын геометр дундаж дамжуулалт 23.6x-ээр нэмэгдэж, десериалчлалт 28.8x-ээр нэмэгдэж, эхний хэмжээ 87.6%-ээр буурсан

![MoonBit сериалчлалт болон десериалчлалтын дамжуулалтын харьцуулалт (Native болон Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit кодчлолын хэмжээний харьцуулалт (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-тэй харьцуулах геометр дундаж дамжуулалтын нэмэгдэл: сериалчлалт 31.0x, десериалчлалт 8.9x
- `core/json`-той харьцуулах геометр дундаж дамжуулалтын нэмэгдэл: сериалчлалт 33.1x, десериалчлалт 26.7x

- `log` (10 мянган бүтэцлэгдсэн лог): сериалчлалтын дамжуулалт `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; десериалчлалтын дамжуулалт `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 мянган 3D гурвалжин): сериалчлалтын дамжуулалт `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; десериалчлалтын дамжуулалт `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 налуу тоглогчийн архив): сериалчлалтын дамжуулалт `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; десериалчлалтын дамжуулалт `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1000 объект шинэчлэлт): сериалчлалтын дамжуулалт `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; десериалчлалтын дамжуулалт `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-тэй харьцуулах геометр дундаж дамжуулалтын нэмэгдэл: сериалчлалт 8.8x, десериалчлалт 13.0x
- `core/json`-той харьцуулах геометр дундаж дамжуулалтын нэмэгдэл: сериалчлалт 16.8x, десериалчлалт 31.1x

- `log` (10 мянган бүтэцлэгдсэн лог): сериалчлалтын дамжуулалт `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; десериалчлалтын дамжуулалт `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 мянган 3D гурвалжин): сериалчлалтын дамжуулалт `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; десериалчлалтын дамжуулалт `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 налуу тоглогчийн архив): сериалчлалтын дамжуулалт `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; десериалчлалтын дамжуулалт `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1000 объект шинэчлэлт): сериалчлалтын дамжуулалт `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; десериалчлалтын дамжуулалт `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Кодчлолын хэмжээ болон тодорхойлолтын хаш

- `log` (10 мянган бүтэцтэй лог): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% хэмнэлттэй), `json` 1.76 MiB (80.5% хэмнэлттэй)
- `mesh` (25 мянган 3D гурвалжин): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% хэмнэлттэй), `json` 7.47 MiB (86.6% хэмнэлттэй)
- `minecraft_savedata`（500 ойлгосон тоглогчийн профайл）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（хэмнэлт 72.0%），`json` 1.64 MiB（хэмнэлт 90.0%）
- `mk48`（1 мянган объект шинэчлэлт）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（хэмнэлт 52.2%），`json` 9.21 MiB（хэмнэлт 90.9%）
