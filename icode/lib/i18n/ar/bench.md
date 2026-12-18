بناءً على أربع مجموعات بيانات من [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log` و`mesh` و`minecraft_savedata` و`mk48`)، على منصتي Native (Apple M2 Max) وWasm-GC (moonrun release)، تمت مقارنة `icode` بـ `moonbitlang/protobuf` الرسمية والمكتبة القياسية `@json`:

- مقارنةً بـ `moonbitlang/protobuf`: تحسّن متوسط الإنتاجية الهندسي للتسلسل ثنائي الهدف بنسبة 16.5x، وإلغاء التسلسل بنسبة 10.8x، مع انخفاض الحجم الأصلي بنسبة 57.5%
- مقارنةً بـ `core/json`: تحسّن متوسط الإنتاجية الهندسي للتسلسل ثنائي الهدف بنسبة 23.6x، وإلغاء التسلسل بنسبة 28.8x، مع انخفاض الحجم الأصلي بنسبة 87.6%

![مقارنة إنتاجية التسلسل وإلغاء التسلسل في MoonBit (Native و Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![مقارنة حجم الترميز في MoonBit (icode وmoonbitlang/protobuf وJSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- تحسّن متوسط الإنتاجية الهندسي مقارنةً بـ `moonbitlang/protobuf`: التسلسل 31.0x، وإلغاء التسلسل 8.9x
- تحسّن متوسط الإنتاجية الهندسي مقارنةً بـ `core/json`: التسلسل 33.1x، وإلغاء التسلسل 26.7x

- `log` (10 آلاف سجل مُنظَّم): إنتاجية التسلسل `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s؛ إنتاجية إلغاء التسلسل `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 ألف مثلث ثلاثي الأبعاد): إنتاجية التسلسل `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s؛ إنتاجية إلغاء التسلسل `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 ملف لاعب متداخل): إنتاجية التسلسل `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s؛ إنتاجية إلغاء التسلسل `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 ألف تحديث لكائنات): إنتاجية التسلسل `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s؛ إنتاجية إلغاء التسلسل `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- تحسّن متوسط الإنتاجية الهندسي مقارنةً بـ `moonbitlang/protobuf`: التسلسل 8.8x، وإلغاء التسلسل 13.0x
- تحسّن متوسط الإنتاجية الهندسي مقارنةً بـ `core/json`: التسلسل 16.8x، وإلغاء التسلسل 31.1x

- `log` (10 آلاف سجل مُنظَّم): إنتاجية التسلسل `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s؛ إنتاجية إلغاء التسلسل `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 ألف مثلث ثلاثي الأبعاد): إنتاجية التسلسل `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s؛ إنتاجية إلغاء التسلسل `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 ملف لاعب متداخل): إنتاجية التسلسل `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s؛ إنتاجية إلغاء التسلسل `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 ألف تحديث لكائنات): إنتاجية التسلسل `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s؛ إنتاجية إلغاء التسلسل `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### حجم الترميز والملخّص الحتمي

- `log` (10 آلاف سجلّ مُنظَّم): `icode` 351.4 KiB (359805 B، fnv64 `4656c3b0436bcfb2`)، `protobuf` 864.9 KiB (توفير 59.4%)، `json` 1.76 MiB (توفير 80.5%)
- `mesh` (25 ألف مثلث ثلاثي الأبعاد): `icode` 1.00 MiB (1050106 B، fnv64 `cdc60e698f493558`)، `protobuf` 1.67 MiB (توفير 40.0%)، `json` 7.47 MiB (توفير 86.6%)
- `minecraft_savedata` (500 ملف لاعب متداخل): `icode` 168.1 KiB (172086 B، fnv64 `ccb4ad8c8fd59e6a`)، `protobuf` 599.2 KiB (توفير 72.0%)، `json` 1.64 MiB (توفير 90.0%)
- `mk48` (1000 تحديث للكائنات): `icode` 856.1 KiB (876601 B، fnv64 `379d8bf345a2631c`)، `protobuf` 1.75 MiB (توفير 52.2%)، `json` 9.21 MiB (توفير 90.9%)
