[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark)-এর চারটি ডেটাসেট (`log`, `mesh`, `minecraft_savedata`, `mk48`) ব্যবহার করে Native (Apple M2 Max) ও Wasm-GC (moonrun release) পরিবেশে `icode`-কে অফিসিয়াল `moonbitlang/protobuf` এবং স্ট্যান্ডার্ড লাইব্রেরির `@json`-এর সঙ্গে তুলনা করা হয়েছে:

- `moonbitlang/protobuf`-এর তুলনায়: ডুয়াল-টার্গেট সিরিয়ালাইজেশনের জ্যামিতিক গড় থ্রুপুট 16.5x বৃদ্ধি, ডি-সিরিয়ালাইজেশন 10.8x বৃদ্ধি, মূল ভলিউম 57.5% হ্রাস
- `core/json`-এর তুলনায়: ডুয়াল-টার্গেট সিরিয়ালাইজেশনের জ্যামিতিক গড় থ্রুপুট 23.6x বৃদ্ধি, ডি-সিরিয়ালাইজেশন 28.8x বৃদ্ধি, মূল ভলিউম 87.6% হ্রাস

![MoonBit সিরিয়ালাইজেশন ও ডি-সিরিয়ালাইজেশন থ্রুপুট তুলনা (Native এবং Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit এনকোডিং আকার তুলনা (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf`-এর তুলনায় জ্যামিতিক গড় থ্রুপুট বৃদ্ধি: সিরিয়ালাইজেশন 31.0x, ডি-সিরিয়ালাইজেশন 8.9x
- `core/json`-এর তুলনায় জ্যামিতিক গড় থ্রুপুট বৃদ্ধি: সিরিয়ালাইজেশন 33.1x, ডি-সিরিয়ালাইজেশন 26.7x

- `log` (10 হাজার স্ট্রাকচার্ড লগ): সিরিয়ালাইজেশন থ্রুপুট `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 হাজার 3D ত্রিভুজ): সিরিয়ালাইজেশন থ্রুপুট `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500টি নেস্টেড প্লেয়ার প্রোফাইল): সিরিয়ালাইজেশন থ্রুপুট `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 হাজার এন্টিটি আপডেট): সিরিয়ালাইজেশন থ্রুপুট `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf`-এর তুলনায় জ্যামিতিক গড় থ্রুপুট বৃদ্ধি: সিরিয়ালাইজেশন 8.8x, ডি-সিরিয়ালাইজেশন 13.0x
- `core/json`-এর তুলনায় জ্যামিতিক গড় থ্রুপুট বৃদ্ধি: সিরিয়ালাইজেশন 16.8x, ডি-সিরিয়ালাইজেশন 31.1x

- `log` (10 হাজার স্ট্রাকচার্ড লগ): সিরিয়ালাইজেশন থ্রুপুট `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 হাজার 3D ত্রিভুজ): সিরিয়ালাইজেশন থ্রুপুট `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500টি নেস্টেড প্লেয়ার প্রোফাইল): সিরিয়ালাইজেশন থ্রুপুট `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 হাজার এন্টিটি আপডেট): সিরিয়ালাইজেশন থ্রুপুট `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ডি-সিরিয়ালাইজেশন থ্রুপুট `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### এনকোডিং আকার ও নির্ধারক সারসংক্ষেপ

- `log` (10 হাজার স্ট্রাকচার্ড লগ): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% সাশ্রয়), `json` 1.76 MiB (80.5% সাশ্রয়)
- `mesh` (25 হাজার 3D ত্রিভুজ): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% সাশ্রয়), `json` 7.47 MiB (86.6% সাশ্রয়)
- `minecraft_savedata`（500টি নেস্টেড প্লেয়ার প্রোফাইল）：`icode` 168.1 KiB（172086 B, fnv64 `ccb4ad8c8fd59e6a`）, `protobuf` 599.2 KiB（72.0% সঞ্চয়）, `json` 1.64 MiB（90.0% সঞ্চয়）
- `mk48`（1 হাজারটি এন্টিটি আপডেট）：`icode` 856.1 KiB（876601 B, fnv64 `379d8bf345a2631c`）, `protobuf` 1.75 MiB（52.2% সঞ্চয়）, `json` 9.21 MiB（90.9% সঞ্চয়）
