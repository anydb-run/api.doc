[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) нигезендәге дүрт мәгълүматлар җыелмасын (`log`, `mesh`, `minecraft_savedata`, `mk48`) кулланып, Native (Apple M2 Max) һәм Wasm-GC (moonrun release) шартларында `icode`-ны рәсми `moonbitlang/protobuf` һәм стандарт китапханә `@json` белән чагыштыру:

- `moonbitlang/protobuf` белән чагыштырганда: ике максатлы сериализациянең геометрик уртача үткәрү тизлеге 16.5x арткан, десериализация үткәрү тизлеге 10.8x арткан, башлангыч күләм 57.5% кимегән
- `core/json` белән чагыштырганда: ике максатлы сериализациянең геометрик уртача үткәрү тизлеге 23.6x арткан, десериализация үткәрү тизлеге 28.8x арткан, башлангыч күләм 87.6% кимегән

![MoonBit сериализациясе һәм десериализациясе үткәрү тизлеген чагыштыру (Native һәм Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit кодлау күләмен чагыштыру (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` белән чагыштырганда геометрик уртача үткәрү тизлеге артуы: сериализация 31.0x, десериализация 8.9x
- `core/json` белән чагыштырганда геометрик уртача үткәрү тизлеге артуы: сериализация 33.1x, десериализация 26.7x

- `log` (10 мең структуризацияләнгән лог язмасы): сериализация үткәрү тизлеге: `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; десериализация үткәрү тизлеге: `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 мең 3D өчпочмак): сериализация үткәрү тизлеге: `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; десериализация үткәрү тизлеге: `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 эчке уенчы профиле): сериализация үткәрү тизлеге: `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; десериализация үткәрү тизлеге: `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 мең объект яңартуы): сериализация үткәрү тизлеге: `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; десериализация үткәрү тизлеге: `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` белән чагыштырганда геометрик уртача үткәрү тизлеге артуы: сериализация 8.8x, десериализация 13.0x
- `core/json` белән чагыштырганда геометрик уртача үткәрү тизлеге артуы: сериализация 16.8x, десериализация 31.1x

- `log` (10 мең структуризацияләнгән лог язмасы): сериализация үткәрү тизлеге: `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; десериализация үткәрү тизлеге: `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 мең 3D өчпочмак): сериализация үткәрү тизлеге: `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; десериализация үткәрү тизлеге: `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 эчке уенчы профиле): сериализация үткәрү тизлеге: `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; десериализация үткәрү тизлеге: `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 мең объект яңартуы): сериализация үткәрү тизлеге: `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; десериализация үткәрү тизлеге: `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Кодлау күләме һәм детерминистик йомгак

- `log` (10 мең структуризацияләнгән лог язмасы): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% экономия), `json` 1.76 MiB (80.5% экономия)
- `mesh` (25 мең 3D өчпочмак): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% экономия), `json` 7.47 MiB (86.6% экономия)
- `minecraft_savedata`（500 катламлы уенчы профиле）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% саклау），`json` 1.64 MiB（90.0% саклау）
- `mk48`（1 мең сущность яңартуы）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% саклау），`json` 9.21 MiB（90.9% саклау）
