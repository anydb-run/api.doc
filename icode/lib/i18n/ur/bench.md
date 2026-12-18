[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) کے چار ڈیٹا سیٹس (`log`، `mesh`، `minecraft_savedata`، `mk48`) کی بنیاد پر، Native (Apple M2 Max) اور Wasm-GC (moonrun release) میں `icode` کا سرکاری `moonbitlang/protobuf` اور اسٹینڈرڈ لائبریری `@json` سے موازنہ:

- `moonbitlang/protobuf` کے مقابلے میں: دونوں ٹارگٹس کی سیرلائزیشن کا جیومیٹریک اوسط تھروٹپٹ 16.5 گنا بہتر، ڈیسیرلائزیشن 10.8 گنا بہتر، اصل حجم 57.5% کم
- `core/json` کے مقابلے میں: دونوں ٹارگٹس کی سیرلائزیشن کا جیومیٹریک اوسط تھروٹپٹ 23.6 گنا بہتر، ڈیسیرلائزیشن 28.8 گنا بہتر، اصل حجم 87.6% کم

![MoonBit سیرلائزیشن اور ڈیسیرلائزیشن تھروٹپٹ کا موازنہ (Native اور Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit انکوڈنگ کے حجم کا موازنہ (icode، moonbitlang/protobuf، JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` کے مقابلے میں جیومیٹریک اوسط تھروٹپٹ میں اضافہ: سیرلائزیشن 31.0 گنا، ڈیسیرلائزیشن 8.9 گنا
- `core/json` کے مقابلے میں جیومیٹریک اوسط تھروٹپٹ میں اضافہ: سیرلائزیشن 33.1 گنا، ڈیسیرلائزیشن 26.7 گنا

- `log` (10 ہزار ساختی لاگز): سیرلائزیشن تھروٹپٹ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 ہزار 3D مثلثات): سیرلائزیشن تھروٹپٹ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 نیسٹڈ پلیئر پروفائلز): سیرلائزیشن تھروٹپٹ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 ہزار اینٹیٹی اپڈیٹس): سیرلائزیشن تھروٹپٹ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` کے مقابلے میں جیومیٹریک اوسط تھروٹپٹ میں اضافہ: سیرلائزیشن 8.8 گنا، ڈیسیرلائزیشن 13.0 گنا
- `core/json` کے مقابلے میں جیومیٹریک اوسط تھروٹپٹ میں اضافہ: سیرلائزیشن 16.8 گنا، ڈیسیرلائزیشن 31.1 گنا

- `log` (10 ہزار ساختی لاگز): سیرلائزیشن تھروٹپٹ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 ہزار 3D مثلثات): سیرلائزیشن تھروٹپٹ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 نیسٹڈ پلیئر پروفائلز): سیرلائزیشن تھروٹپٹ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 ہزار اینٹیٹی اپڈیٹس): سیرلائزیشن تھروٹپٹ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s؛ ڈیسیرلائزیشن تھروٹپٹ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### انکوڈنگ کا حجم اور ڈیٹرمنسزم کا خلاصہ

- `log` (10 ہزار اسٹرکچرڈ لاگ اندراجات): `icode` 351.4 KiB (359805 B، fnv64 `4656c3b0436bcfb2`)، `protobuf` 864.9 KiB (59.4% بچت)، `json` 1.76 MiB (80.5% بچت)
- `mesh` (25 ہزار 3D مثلث): `icode` 1.00 MiB (1050106 B، fnv64 `cdc60e698f493558`)، `protobuf` 1.67 MiB (40.0% بچت)، `json` 7.47 MiB (86.6% بچت)
- `minecraft_savedata`（500 نیسٹڈ کھلاڑی فائلیں）：`icode` 168.1 KiB（172086 B، fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% کی بچت），`json` 1.64 MiB（90.0% کی بچت）
- `mk48`（1 ہزار اینٹیٹی اپ ڈیٹس）：`icode` 856.1 KiB（876601 B، fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% کی بچت），`json` 9.21 MiB（90.9% کی بچت）
