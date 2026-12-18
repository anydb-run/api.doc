[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) ಆಧಾರಿತ ನಾಲ್ಕು ಡೇಟಾಸೆಟ್‌ಗಳನ್ನು (`log`, `mesh`, `minecraft_savedata`, `mk48`) ಬಳಸಿ, Native (Apple M2 Max) ಮತ್ತು Wasm-GC (moonrun release) ಪರಿಸರಗಳಲ್ಲಿ `icode` ಅನ್ನು ಅಧಿಕೃತ `moonbitlang/protobuf` ಹಾಗೂ ಮಾನಕ ಲೈಬ್ರರಿ `@json` ಜೊತೆ ಹೋಲಿಸಲಾಗಿದೆ:

- `moonbitlang/protobuf` ಗೆ ಹೋಲಿಸಿದರೆ: ಡ್ಯುಯಲ್-ಟಾರ್ಗೆಟ್ ಸೀರಿಯಲೈಸೇಶನ್‌ನ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ 16.5x ಹೆಚ್ಚಳ, ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ 10.8x ಹೆಚ್ಚಳ, ಮೂಲ ಗಾತ್ರ 57.5% ಕಡಿಮೆ
- `core/json` ಗೆ ಹೋಲಿಸಿದರೆ: ಡ್ಯುಯಲ್-ಟಾರ್ಗೆಟ್ ಸೀರಿಯಲೈಸೇಶನ್‌ನ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ 23.6x ಹೆಚ್ಚಳ, ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ 28.8x ಹೆಚ್ಚಳ, ಮೂಲ ಗಾತ್ರ 87.6% ಕಡಿಮೆ

![MoonBit ಸೀರಿಯಲೈಸೇಶನ್ ಮತ್ತು ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ ಹೋಲಿಕೆ (Native ಮತ್ತು Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit ಎನ್‌ಕೋಡಿಂಗ್ ಗಾತ್ರ ಹೋಲಿಕೆ (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- `moonbitlang/protobuf` ಗೆ ಹೋಲಿಸಿದ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ ಹೆಚ್ಚಳ: ಸೀರಿಯಲೈಸೇಶನ್ 31.0x, ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ 8.9x
- `core/json` ಗೆ ಹೋಲಿಸಿದ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ ಹೆಚ್ಚಳ: ಸೀರಿಯಲೈಸೇಶನ್ 33.1x, ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ 26.7x

- `log` (10 ಸಾವಿರ ರಚಿತ ಲಾಗ್‌ಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh` (25 ಸಾವಿರ 3D ತ್ರಿಕೋನಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata` (500 ನೆಸ್ಟ್ ಮಾಡಿದ ಆಟಗಾರರ ಫೈಲ್‌ಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48` (1 ಸಾವಿರ ಎಂಟಿಟಿ ಅಪ್‌ಡೇಟ್‌ಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC (moonrun · release)

- `moonbitlang/protobuf` ಗೆ ಹೋಲಿಸಿದ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ ಹೆಚ್ಚಳ: ಸೀರಿಯಲೈಸೇಶನ್ 8.8x, ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ 13.0x
- `core/json` ಗೆ ಹೋಲಿಸಿದ ಜ್ಯಾಮಿತೀಯ ಸರಾಸರಿ ಥ್ರೂಪುಟ್ ಹೆಚ್ಚಳ: ಸೀರಿಯಲೈಸೇಶನ್ 16.8x, ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ 31.1x

- `log` (10 ಸಾವಿರ ರಚಿತ ಲಾಗ್‌ಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh` (25 ಸಾವಿರ 3D ತ್ರಿಕೋನಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata` (500 ನೆಸ್ಟ್ ಮಾಡಿದ ಆಟಗಾರರ ಫೈಲ್‌ಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48` (1 ಸಾವಿರ ಎಂಟಿಟಿ ಅಪ್‌ಡೇಟ್‌ಗಳು): ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s; ಅನ್‌ಸೀರಿಯಲೈಸೇಶನ್ ಥ್ರೂಪುಟ್ `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### ಎನ್‌ಕೋಡಿಂಗ್ ಗಾತ್ರ ಮತ್ತು ನಿರ್ಣಾಯಕ ಸಾರಾಂಶ

- `log` (10 ಸಾವಿರ ಸಂರಚಿತ ಲಾಗ್‌ಗಳು): `icode` 351.4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864.9 KiB (59.4% ಉಳಿತಾಯ), `json` 1.76 MiB (80.5% ಉಳಿತಾಯ)
- `mesh` (25 ಸಾವಿರ 3D ತ್ರಿಕೋನಗಳು): `icode` 1.00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1.67 MiB (40.0% ಉಳಿತಾಯ), `json` 7.47 MiB (86.6% ಉಳಿತಾಯ)
- `minecraft_savedata`（500 ನೆಸ್ಟ್ ಮಾಡಲಾದ ಆಟಗಾರರ ಪ್ರೊಫೈಲ್‌ಗಳು）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（72.0% ಉಳಿತಾಯ），`json` 1.64 MiB（90.0% ಉಳಿತಾಯ）
- `mk48`（1 ಸಾವಿರ ಎಂಟಿಟಿ ನವೀಕರಣಗಳು）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（52.2% ಉಳಿತಾಯ），`json` 9.21 MiB（90.9% ಉಳಿತಾಯ）
