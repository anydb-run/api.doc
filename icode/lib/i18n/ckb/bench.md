بە پشتبەستن بە چوار کۆمەڵەدراوەی [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`، `mesh`، `minecraft_savedata` و `mk48`)، لە ژێر Native (Apple M2 Max) و Wasm-GC (moonrun release)دا، `icode` بە `moonbitlang/protobuf`ی فەرمی و `@json`ی کتێبخانەی ستاندارد بەراورد کراوە:

- بە بەراورد لەگەڵ `moonbitlang/protobuf`: تێپاسی تێکڕای جیۆمەتریی سێریالەکردنی دوو-ئامانج 16.5x و داسێریالەکردن 10.8x زیاد بووە، قەبارەی سەرەتایییش 57.5% کەم بووەتەوە
- بە بەراورد لەگەڵ `core/json`: تێپاسی تێکڕای جیۆمەتریی سێریالەکردنی دوو-ئامانج 23.6x و داسێریالەکردن 28.8x زیاد بووە، قەبارەی سەرەتایییش 87.6% کەم بووەتەوە

![بەراوردی تێپاسی سێریالەکردن و داسێریالەکردنی MoonBit (Native و Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![بەراوردی قەبارەی کۆدکردنی MoonBit (icode، moonbitlang/protobuf و JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- زیادبوونی تێپاسی تێکڕای جیۆمەتری بە بەراورد لەگەڵ `moonbitlang/protobuf`: سێریالەکردن 31.0x، داسێریالەکردن 8.9x
- زیادبوونی تێپاسی تێکڕای جیۆمەتری بە بەراورد لەگەڵ `core/json`: سێریالەکردن 33.1x، داسێریالەکردن 26.7x

- `log` (10 هەزار تۆماری پێکهاتەدار): تێپاسی سێریالەکردن `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s؛ تێپاسی داسێریالەکردن `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 هەزار سێگۆشەی 3D): تێپاسی سێریالەکردن `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s؛ تێپاسی داسێریالەکردن `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 پروفایلی یاریزانی ناوچین): تێپاسی سێریالەکردن `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s؛ تێپاسی داسێریالەکردن `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 هەزار نوێکردنەوەی ئەنیتێ): تێپاسی سێریالەکردن `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s؛ تێپاسی داسێریالەکردن `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- زیادبوونی تێپاسی تێکڕای جیۆمەتری بە بەراورد لەگەڵ `moonbitlang/protobuf`: سێریالەکردن 8.8x، داسێریالەکردن 13.0x
- زیادبوونی تێپاسی تێکڕای جیۆمەتری بە بەراورد لەگەڵ `core/json`: سێریالەکردن 16.8x، داسێریالەکردن 31.1x

- `log` (10 هەزار تۆماری پێکهاتەدار): تێپاسی سێریالەکردن `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s؛ تێپاسی داسێریالەکردن `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 هەزار سێگۆشەی 3D): تێپاسی سێریالەکردن `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s؛ تێپاسی داسێریالەکردن `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 پروفایلی یاریزانی ناوچین): تێپاسی سێریالەکردن `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s؛ تێپاسی داسێریالەکردن `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 هەزار نوێکردنەوەی ئەنیتێ): تێپاسی سێریالەکردن `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s؛ تێپاسی داسێریالەکردن `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### قەبارەی کۆدکردن و پوختەی دیاریکراو

- `log` (10 هەزار تۆماری پێکهاتەدار): `icode` 351.4 KiB (359805 B، fnv64 `4656c3b0436bcfb2`)، `protobuf` 864.9 KiB (پاشەکەوتی 59.4%)، `json` 1.76 MiB (پاشەکەوتی 80.5%)
- `mesh` (25 هەزار سێگۆشەی 3D): `icode` 1.00 MiB (1050106 B، fnv64 `cdc60e698f493558`)، `protobuf` 1.67 MiB (پاشەکەوتی 40.0%)، `json` 7.47 MiB (پاشەکەوتی 86.6%)
- `minecraft_savedata` (500 پرۆفایلی یاریزانی لەناو یەکتر): `icode` 168.1 KiB (172086 B، fnv64 `ccb4ad8c8fd59e6a`)، `protobuf` 599.2 KiB (پاشەکەوتکردنی 72.0%)، `json` 1.64 MiB (پاشەکەوتکردنی 90.0%)
- `mk48` (1 هەزار نوێکردنەوەی هەوڵەکی): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (پاشەکەوتی 52.2%), `json` 9.21 MiB (پاشەکەوتی 90.9%)
