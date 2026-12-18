[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) نىڭ تۆت گۇرۇپپا سانلىق مەلۇمات توپلامى (`log`، `mesh`، `minecraft_savedata`، `mk48`) غا ئاساسەن، Native (Apple M2 Max) ۋە Wasm-GC (moonrun release) مۇھىتىدا `icode` نى رەسمىي `moonbitlang/protobuf` ۋە ئۆلچەملىك كۇتۇپخانا `@json` بىلەن سېلىشتۇرۇش:

- `moonbitlang/protobuf` غا سېلىشتۇرغاندا: قوش نىشانلىق سېرىيلاشتۇرۇش گېئومېتىرىك ئوتتۇرىچە ئىجتىمائىي ھاسىلى 16.5x ئاشقان، سېرىيلاشتۇرۇشتىن قايتۇرۇش 10.8x ئاشقان، ئەسلى ھەجىمى 57.5% كىچىكلىگەن
- `core/json` غا سېلىشتۇرغاندا: قوش نىشانلىق سېرىيلاشتۇرۇش گېئومېتىرىك ئوتتۇرىچە ئىجتىمائىي ھاسىلى 23.6x ئاشقان، سېرىيلاشتۇرۇشتىن قايتۇرۇش 28.8x ئاشقان، ئەسلى ھەجىمى 87.6% كىچىكلىگەن

![MoonBit سېرىيلاشتۇرۇش ۋە سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىل سېلىشتۇرمىسى（Native ۋە Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit نىڭ كودلاش ھەجىمى سېلىشتۇرۇشى (icode، moonbitlang/protobuf، JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` غا سېلىشتۇرغاندا گېئومېتىرىك ئوتتۇرىچە ئىجتىمائىي ھاسىل ئېشىشى: سېرىيلاشتۇرۇش 31.0x، سېرىيلاشتۇرۇشتىن قايتۇرۇش 8.9x
- `core/json` غا سېلىشتۇرغاندا گېئومېتىرىك ئوتتۇرىچە ئىجتىمائىي ھاسىل ئېشىشى: سېرىيلاشتۇرۇش 33.1x، سېرىيلاشتۇرۇشتىن قايتۇرۇش 26.7x

- `log`（10 مىڭ دانە قۇرۇلمىلىق خاتىرە）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（25 مىڭ دانە 3D ئۈچبۇلۇڭ）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（500 دانە قاتلاملىق ئوينىغۇچى ئارخىپى）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（1 مىڭ دانە جىسىم يېڭىلاش）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` غا سېلىشتۇرغاندا گېئومېتىرىك ئوتتۇرىچە ئىجتىمائىي ھاسىل ئېشىشى: سېرىيلاشتۇرۇش 8.8x، سېرىيلاشتۇرۇشتىن قايتۇرۇش 13.0x
- `core/json` غا سېلىشتۇرغاندا گېئومېتىرىك ئوتتۇرىچە ئىجتىمائىي ھاسىل ئېشىشى: سېرىيلاشتۇرۇش 16.8x، سېرىيلاشتۇرۇشتىن قايتۇرۇش 31.1x

- `log`（10 مىڭ دانە قۇرۇلمىلىق خاتىرە）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（25 مىڭ دانە 3D ئۈچبۇلۇڭ）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（500 دانە قاتلاملىق ئوينىغۇچى ئارخىپى）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（1 مىڭ دانە جىسىم يېڭىلاش）: سېرىيلاشتۇرۇش ئىجتىمائىي ھاسىلى `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s؛ سېرىيلاشتۇرۇشتىن قايتۇرۇش ئىجتىمائىي ھاسىلى `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### كودلاش ھەجىمى ۋە ثابت خۇلاسىلەر

- `log` (10 مىڭ تۈزۈلمىلىك خاتىرە): `icode` 351.4 KiB (359805 B، fnv64 `4656c3b0436bcfb2`)، `protobuf` 864.9 KiB (59.4% تېجەلگەن)، `json` 1.76 MiB (80.5% تېجەلگەن)
- `mesh` (25 مىڭ دانە 3D ئۈچبۇلۇڭ): `icode` 1.00 MiB (1050106 B، fnv64 `cdc60e698f493558`)، `protobuf` 1.67 MiB (40.0% تېجەلگەن)، `json` 7.47 MiB (86.6% تېجەلگەن)
- `minecraft_savedata`（500 قەۋەتلىك ئويۇنچى پروفىلى）：`icode` 168.1 KiB（172086 B، fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% تېجەيدۇ），`json` 1.64 MiB（90.0% تېجەيدۇ）
- `mk48`（1 مىڭ دانە ئەترەت يېڭىلىنىشى）：`icode` 856.1 KiB（876601 B، fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% تېجەيدۇ），`json` 9.21 MiB（90.9% تېجەيدۇ）
