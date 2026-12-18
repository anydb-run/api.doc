Dựa trên bốn bộ dữ liệu của [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) (`log`, `mesh`, `minecraft_savedata`, `mk48`), trên nền tảng Native (Apple M2 Max) và Wasm-GC (moonrun release), so sánh `icode` với `moonbitlang/protobuf` chính thức và thư viện chuẩn `@json`:

- So với `moonbitlang/protobuf`: thông lượng trung bình nhân học của tuần tự hóa hai mục tiêu tăng 16,5x, giải tuần tự hóa tăng 10,8x, kích thước gốc giảm 57,5%
- So với `core/json`: thông lượng trung bình nhân học của tuần tự hóa hai mục tiêu tăng 23,6x, giải tuần tự hóa tăng 28,8x, kích thước gốc giảm 87,6%

![So sánh thông lượng tuần tự hóa và giải tuần tự hóa của MoonBit (Native và Wasm-GC)](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![So sánh kích thước mã hóa của MoonBit (icode, moonbitlang/protobuf, JSON)](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native (Apple M2 Max · aarch64 · SIMD)

- Tăng thông lượng trung bình nhân học so với `moonbitlang/protobuf`: tuần tự hóa 31,0x, giải tuần tự hóa 8,9x
- Tăng thông lượng trung bình nhân học so với `core/json`: tuần tự hóa 33,1x, giải tuần tự hóa 26,7x

- `log` (10.000 bản ghi nhật ký có cấu trúc): thông lượng tuần tự hóa `icode` 2,34k ops/s / `protobuf` 56,3 ops/s / `json` 106 ops/s; thông lượng giải tuần tự hóa `icode` 1,84k ops/s / `protobuf` 187 ops/s / `json` 81,9 ops/s
- `mesh` (25.000 tam giác 3D): thông lượng tuần tự hóa `icode` 749 ops/s / `protobuf` 38,8 ops/s / `json` 17,4 ops/s; thông lượng giải tuần tự hóa `icode` 823 ops/s / `protobuf` 80,1 ops/s / `json` 20,0 ops/s
- `minecraft_savedata` (500 hồ sơ người chơi lồng nhau): thông lượng tuần tự hóa `icode` 2,96k ops/s / `protobuf` 64,8 ops/s / `json` 97,2 ops/s; thông lượng giải tuần tự hóa `icode` 1,95k ops/s / `protobuf` 189 ops/s / `json` 79,5 ops/s
- `mk48` (1.000 bản cập nhật thực thể): thông lượng tuần tự hóa `icode` 657 ops/s / `protobuf` 26,2 ops/s / `json` 15,8 ops/s; thông lượng giải tuần tự hóa `icode` 311 ops/s / `protobuf` 51,7 ops/s / `json` 13,9 ops/s

### Wasm-GC (moonrun · release)

- Tăng thông lượng trung bình nhân học so với `moonbitlang/protobuf`: tuần tự hóa 8,8x, giải tuần tự hóa 13,0x
- Tăng thông lượng trung bình nhân học so với `core/json`: tuần tự hóa 16,8x, giải tuần tự hóa 31,1x

- `log` (10.000 bản ghi nhật ký có cấu trúc): thông lượng tuần tự hóa `icode` 673 ops/s / `protobuf` 63,9 ops/s / `json` 80,5 ops/s; thông lượng giải tuần tự hóa `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64,5 ops/s
- `mesh` (25.000 tam giác 3D): thông lượng tuần tự hóa `icode` 346 ops/s / `protobuf` 54,3 ops/s / `json` 11,9 ops/s; thông lượng giải tuần tự hóa `icode` 551 ops/s / `protobuf` 39,9 ops/s / `json` 12,0 ops/s
- `minecraft_savedata` (500 hồ sơ người chơi lồng nhau): thông lượng tuần tự hóa `icode` 900 ops/s / `protobuf` 81,2 ops/s / `json` 81,0 ops/s; thông lượng giải tuần tự hóa `icode` 2,00k ops/s / `protobuf` 101 ops/s / `json` 57,5 ops/s
- `mk48` (1.000 bản cập nhật thực thể): thông lượng tuần tự hóa `icode` 253 ops/s / `protobuf` 31,2 ops/s / `json` 8,7 ops/s; thông lượng giải tuần tự hóa `icode` 309 ops/s / `protobuf` 25,8 ops/s / `json` 7,9 ops/s

### Kích thước mã hóa và tóm tắt tính xác định

- `log` (10.000 bản ghi nhật ký có cấu trúc): `icode` 351,4 KiB (359805 B, fnv64 `4656c3b0436bcfb2`), `protobuf` 864,9 KiB (tiết kiệm 59,4%), `json` 1,76 MiB (tiết kiệm 80,5%)
- `mesh` (25.000 tam giác 3D): `icode` 1,00 MiB (1050106 B, fnv64 `cdc60e698f493558`), `protobuf` 1,67 MiB (tiết kiệm 40,0%), `json` 7,47 MiB (tiết kiệm 86,6%)
- `minecraft_savedata` (500 hồ sơ người chơi lồng nhau): `icode` 168.1 KiB (172086 B, fnv64 `ccb4ad8c8fd59e6a`), `protobuf` 599.2 KiB (tiết kiệm 72.0%), `json` 1.64 MiB (tiết kiệm 90.0%)
- `mk48` (1.000 bản cập nhật thực thể): `icode` 856.1 KiB (876601 B, fnv64 `379d8bf345a2631c`), `protobuf` 1.75 MiB (tiết kiệm 52.2%), `json` 9.21 MiB (tiết kiệm 90.9%)
