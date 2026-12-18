[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) मा आधारित चारवटा डेटासेट（`log`、`mesh`、`minecraft_savedata`、`mk48`） मा Native（Apple M2 Max） र Wasm-GC（moonrun release） वातावरणमा `icode` लाई आधिकारिक `moonbitlang/protobuf` तथा मानक लाइब्रेरी `@json` सँग तुलना गरिएको छ：

- `moonbitlang/protobuf` सँग तुलनामा: दुवै लक्ष्यमा सिरियलाइजेसनको ज्योमेट्रिक औसत थ्रुपुट 16.5x र डि-सिरियलाइजेसन 10.8x ले बढेको छ, मूल आकार 57.5% घटेको छ
- `core/json` सँग तुलनामा: दुवै लक्ष्यमा सिरियलाइजेसनको ज्योमेट्रिक औसत थ्रुपुट 23.6x र डि-सिरियलाइजेसन 28.8x ले बढेको छ, मूल आकार 87.6% घटेको छ

![MoonBit सिरियलाइजेसन र डि-सिरियलाइजेसन थ्रुपुट तुलना (Native र Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit को एन्कोडिङ आकार तुलना（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- `moonbitlang/protobuf` सँग तुलनामा ज्योमेट्रिक औसत थ्रुपुट वृद्धि: सिरियलाइजेसन 31.0x, डि-सिरियलाइजेसन 8.9x
- `core/json` सँग तुलनामा ज्योमेट्रिक औसत थ्रुपुट वृद्धि: सिरियलाइजेसन 33.1x, डि-सिरियलाइजेसन 26.7x

- `log` (10,000 वटा संरचित लग): सिरियलाइजेसन थ्रुपुट `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25,000 वटा 3D त्रिभुज): सिरियलाइजेसन थ्रुपुट `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 वटा नेस्टेड खेलाडी प्रोफाइल): सिरियलाइजेसन थ्रुपुट `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1,000 वटा एन्टिटी अपडेट): सिरियलाइजेसन थ्रुपुट `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- `moonbitlang/protobuf` सँग तुलनामा ज्योमेट्रिक औसत थ्रुपुट वृद्धि: सिरियलाइजेसन 8.8x, डि-सिरियलाइजेसन 13.0x
- `core/json` सँग तुलनामा ज्योमेट्रिक औसत थ्रुपुट वृद्धि: सिरियलाइजेसन 16.8x, डि-सिरियलाइजेसन 31.1x

- `log` (10,000 वटा संरचित लग): सिरियलाइजेसन थ्रुपुट `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25,000 वटा 3D त्रिभुज): सिरियलाइजेसन थ्रुपुट `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 वटा नेस्टेड खेलाडी प्रोफाइल): सिरियलाइजेसन थ्रुपुट `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1,000 वटा एन्टिटी अपडेट): सिरियलाइजेसन थ्रुपुट `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; डि-सिरियलाइजेसन थ्रुपुट `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### एन्कोडिङ आकार र निश्चिततापूर्ण सारांश

- `log`（१०,००० वटा संरचित लग）：`icode` 351.4 KiB（359805 B，fnv64 `4656c3b0436bcfb2`），`protobuf` 864.9 KiB（59.4% बचत），`json` 1.76 MiB（80.5% बचत）
- `mesh`（२५,००० वटा 3D त्रिभुज）：`icode` 1.00 MiB（1050106 B，fnv64 `cdc60e698f493558`），`protobuf` 1.67 MiB（40.0% बचत），`json` 7.47 MiB（86.6% बचत）
- `minecraft_savedata`（500 वटा नेस्ट गरिएका खेलाडी प्रोफाइल）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% बचत），`json` 1.64 MiB（90.0% बचत）
- `mk48`（1 हजार वटा इकाइ अपडेट）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% बचत），`json` 9.21 MiB（90.9% बचत）
