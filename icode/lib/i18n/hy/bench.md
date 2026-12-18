Հիմնվելով [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-ի չորս տվյալների հավաքածուների (`log`, `mesh`, `minecraft_savedata`, `mk48`) վրա՝ Native (Apple M2 Max) և Wasm-GC (moonrun release) միջավայրերում `icode`-ը համեմատվում է պաշտոնական `moonbitlang/protobuf`-ի և ստանդարտ գրադարանի `@json`-ի հետ՝

- Ընդդեմ `moonbitlang/protobuf`-ի՝ երկնպատակ սերիալացման երկրաչափական միջին արտադրողականությունն աճել է 16.5x-ով, ապասերիալացմանը՝ 10.8x-ով, սկզբնական ծավալը նվազել է 57.5%-ով
- Ընդդեմ `core/json`-ի՝ երկնպատակ սերիալացման երկրաչափական միջին արտադրողականությունն աճել է 23.6x-ով, ապասերիալացմանը՝ 28.8x-ով, սկզբնական ծավալը նվազել է 87.6%-ով

![MoonBit-ի սերիալացման և ապասերիալացման արտադրողականության համեմատությունը (Native և Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit-ի կոդավորման ծավալների համեմատությունը (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Ընդդեմ `moonbitlang/protobuf`-ի՝ երկրաչափական միջին արտադրողականության աճը՝ սերիալացում 31.0x, ապասերիալացում 8.9x
- Ընդդեմ `core/json`-ի՝ երկրաչափական միջին արտադրողականության աճը՝ սերիալացում 33.1x, ապասերիալացում 26.7x

- `log` (10 հազար կառուցակարգված լոգեր). սերիալացման արտադրողականություն՝ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 հազար 3D եռանկյուն). սերիալացման արտադրողականություն՝ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 ներդրված խաղացողի պրոֆիլ). սերիալացման արտադրողականություն՝ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 հազար էնտիտիի թարմացում). սերիալացման արտադրողականություն՝ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- Ընդդեմ `moonbitlang/protobuf`-ի՝ երկրաչափական միջին արտադրողականության աճը՝ սերիալացում 8.8x, ապասերիալացում 13.0x
- Ընդդեմ `core/json`-ի՝ երկրաչափական միջին արտադրողականության աճը՝ սերիալացում 16.8x, ապասերիալացում 31.1x

- `log` (10 հազար կառուցակարգված լոգեր). սերիալացման արտադրողականություն՝ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 հազար 3D եռանկյուն). սերիալացման արտադրողականություն՝ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 ներդրված խաղացողի պրոֆիլ). սերիալացման արտադրողականություն՝ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 հազար էնտիտիի թարմացում). սերիալացման արտադրողականություն՝ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s․ ապասերիալացման արտադրողականություն՝ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### Կոդավորման ծավալ և դետերմինիստիկ ամփոփագիր

- `log` (10 հազար կառուցվածքային լոգեր)՝ `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (խնայողություն՝ 59.4%), `json` 1.76 MiB (խնայողություն՝ 80.5%)
- `mesh` (25 հազար 3D եռանկյուն)՝ `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (խնայողություն՝ 40.0%), `json` 7.47 MiB (խնայողություն՝ 86.6%)
- `minecraft_savedata`（500 ներդրված խաղացողի պրոֆիլ）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% խնայողություն），`json` 1.64 MiB（90.0% խնայողություն）
- `mk48`（1 հազար էնտիտիի թարմացում）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% խնայողություն），`json` 9.21 MiB（90.9% խնայողություն）
