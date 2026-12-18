[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ৰ চাৰিটা ডেটাছেট（`log`、`mesh`、`minecraft_savedata`、`mk48`） ক ভিত্তি কৰি, Native（Apple M2 Max） আৰু Wasm-GC（moonrun release） ত `icode` ক অফিচিয়েল `moonbitlang/protobuf` আৰু ষ্টেণ্ডাৰ্ড লাইব্ৰেৰী `@json` ৰ সৈতে তুলনা কৰা হ'ল:

- `moonbitlang/protobuf`-ৰ তুলনাত: দুয়োটা টার্গেটৰ সেৰিয়েলাইজেচনৰ জ্যামিতিক গড় থ্ৰুপুটত 16.5x বৃদ্ধি, ডিছেৰিয়েলাইজেচনত 10.8x বৃদ্ধি, মূল আকাৰত 57.5% হ্ৰাস
- `core/json`-ৰ তুলনাত: দুয়োটা টার্গেটৰ সেৰিয়েলাইজেচনৰ জ্যামিতিক গড় থ্ৰুপুটত 23.6x বৃদ্ধি, ডিছেৰিয়েলাইজেচনত 28.8x বৃদ্ধি, মূল আকাৰত 87.6% হ্ৰাস

![MoonBit সেৰিয়েলাইজেচন আৰু ডিছেৰিয়েলাইজেচন থ্ৰুপুট তুলনা (Native আৰু Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit এনকোডিং আকাৰৰ তুলনা（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- `moonbitlang/protobuf`-ৰ তুলনাত জ্যামিতিক গড় থ্ৰুপুট বৃদ্ধি: সেৰিয়েলাইজেচন 31.0x, ডিছেৰিয়েলাইজেচন 8.9x
- `core/json`-ৰ তুলনাত জ্যামিতিক গড় থ্ৰুপুট বৃদ্ধি: সেৰিয়েলাইজেচন 33.1x, ডিছেৰিয়েলাইজেচন 26.7x

- `log` (10,000 টা গঠনগত লগ): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 টা 3D ত্ৰিভুজ): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 টা নেছ্টেড খেলুৱৈ প্ৰ'ফাইল): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 টা এণ্টিটি আপডেট): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- `moonbitlang/protobuf`-ৰ তুলনাত জ্যামিতিক গড় থ্ৰুপুট বৃদ্ধি: সেৰিয়েলাইজেচন 8.8x, ডিছেৰিয়েলাইজেচন 13.0x
- `core/json`-ৰ তুলনাত জ্যামিতিক গড় থ্ৰুপুট বৃদ্ধি: সেৰিয়েলাইজেচন 16.8x, ডিছেৰিয়েলাইজেচন 31.1x

- `log` (10,000 টা গঠনগত লগ): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 টা 3D ত্ৰিভুজ): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 টা নেছ্টেড খেলুৱৈ প্ৰ'ফাইল): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 টা এণ্টিটি আপডেট): সেৰিয়েলাইজেচন থ্ৰুপুট `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ডিছেৰিয়েলাইজেচন থ্ৰুপুট `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### এনকোডিং আকাৰ আৰু নিৰ্ধাৰিত সামৰি

- `log`（10,000 টা ষ্ট্ৰাকচাৰ্ড লগ）: `icode` 351.4 KiB（359805 B, fnv64 `4656c3b0436bcfb2`）, `protobuf` 864.9 KiB（59.4% সঞ্চয়）, `json` 1.76 MiB（80.5% সঞ্চয়）
- `mesh`（25,000 টা 3D ত্ৰিভুজ）: `icode` 1.00 MiB（1050106 B, fnv64 `cdc60e698f493558`）, `protobuf` 1.67 MiB（40.0% সঞ্চয়）, `json` 7.47 MiB（86.6% সঞ্চয়）
- `minecraft_savedata`（500 টি নেষ্টেড প্লেয়াৰ প্ৰফাইল）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% সঞ্চয়），`json` 1.64 MiB（90.0% সঞ্চয়）
- `mk48`（1000 টি এণ্টিটি আপডেট）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% সাচেণ্ড），`json` 9.21 MiB（90.9% সাচেণ্ড）
