[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) वर आधारित चार डेटासेट (`log`, `mesh`, `minecraft_savedata`, `mk48`) वापरून, Native (Apple M2 Max) व Wasm-GC (moonrun release) वातावरणात, `icode` ची अधिकृत `moonbitlang/protobuf` व मानक लायब्ररी `@json` यांच्याशी तुलना:

- `moonbitlang/protobuf` च्या तुलनेत: दोन्ही लक्ष्यांसाठी सीरियलायझेशन भूमितीय सरासरी थ्रूपुटमध्ये 16.5x वाढ, डीसीरियलायझेशनमध्ये 10.8x वाढ आणि मूळ आकारात 57.5% घट
- `core/json` च्या तुलनेत: दोन्ही लक्ष्यांसाठी सीरियलायझेशन भूमितीय सरासरी थ्रूपुटमध्ये 23.6x वाढ, डीसीरियलायझेशनमध्ये 28.8x वाढ आणि मूळ आकारात 87.6% घट

![MoonBit सीरियलायझेशन आणि डीसीरियलायझेशन थ्रूपुट तुलना (Native आणि Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit च्या एन्कोडिंग आकाराची तुलना (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` च्या तुलनेत भूमितीय सरासरी थ्रूपुट वाढ: सीरियलायझेशन 31.0x, डीसीरियलायझेशन 8.9x
- `core/json` च्या तुलनेत भूमितीय सरासरी थ्रूपुट वाढ: सीरियलायझेशन 33.1x, डीसीरियलायझेशन 26.7x

- `log` (10 हजार संरचित लॉग्स): सीरियलायझेशन थ्रूपुट `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 हजार 3D त्रिकोण): सीरियलायझेशन थ्रूपुट `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 नेस्टेड खेळाडू प्रोफाइल्स): सीरियलायझेशन थ्रूपुट `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 हजार एंटिटी अपडेट्स): सीरियलायझेशन थ्रूपुट `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` च्या तुलनेत भूमितीय सरासरी थ्रूपुट वाढ: सीरियलायझेशन 8.8x, डीसीरियलायझेशन 13.0x
- `core/json` च्या तुलनेत भूमितीय सरासरी थ्रूपुट वाढ: सीरियलायझेशन 16.8x, डीसीरियलायझेशन 31.1x

- `log` (10 हजार संरचित लॉग्स): सीरियलायझेशन थ्रूपुट `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 हजार 3D त्रिकोण): सीरियलायझेशन थ्रूपुट `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 नेस्टेड खेळाडू प्रोफाइल्स): सीरियलायझेशन थ्रूपुट `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 हजार एंटिटी अपडेट्स): सीरियलायझेशन थ्रूपुट `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; डीसीरियलायझेशन थ्रूपुट `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### एन्कोडिंग आकार आणि निश्चित सारांश

- `log` (10 हजार संरचित लॉग प्रविष्टी): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% बचत), `json` 1.76 MiB (80.5% बचत)
- `mesh` (25 हजार 3D त्रिकोण): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% बचत), `json` 7.47 MiB (86.6% बचत)
- `minecraft_savedata`（500 अंतर्निहित खेळाडू प्रोफाइल）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% बचत），`json` 1.64 MiB（90.0% बचत）
- `mk48`（1 हजार एंटिटी अपडेट）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% बचत），`json` 9.21 MiB（90.9% बचत）
