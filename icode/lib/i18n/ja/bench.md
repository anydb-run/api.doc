[rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) に基づく4つのデータセット（`log`、`mesh`、`minecraft_savedata`、`mk48`）を対象に、Native（Apple M2 Max）と Wasm-GC（moonrun release）環境下で、`icode` を公式の `moonbitlang/protobuf` および標準ライブラリ `@json` と比較：

- `moonbitlang/protobuf` 比：2ターゲットのシリアライズ幾何平均スループットは 16.5 倍向上、デシリアライズは 10.8 倍向上、元サイズは 57.5% 削減
- `core/json` 比：2ターゲットのシリアライズ幾何平均スループットは 23.6 倍向上、デシリアライズは 28.8 倍向上、元サイズは 87.6% 削減

![MoonBit シリアライズ／デシリアライズ スループット比較（Native と Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit のエンコードサイズ比較（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- `moonbitlang/protobuf` 比の幾何平均スループット向上率：シリアライズ 31.0 倍、デシリアライズ 8.9 倍
- `core/json` 比の幾何平均スループット向上率：シリアライズ 33.1 倍、デシリアライズ 26.7 倍

- `log`（1 万件の構造化ログ）：シリアライズスループット `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s；デシリアライズスループット `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（2.5 万個の 3D 三角形）：シリアライズスループット `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s；デシリアライズスループット `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（500 個のネストされたプレイヤーデータ）：シリアライズスループット `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s；デシリアライズスループット `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（1 千件のエンティティ更新）：シリアライズスループット `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s；デシリアライズスループット `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- `moonbitlang/protobuf` 比の幾何平均スループット向上率：シリアライズ 8.8 倍、デシリアライズ 13.0 倍
- `core/json` 比の幾何平均スループット向上率：シリアライズ 16.8 倍、デシリアライズ 31.1 倍

- `log`（1 万件の構造化ログ）：シリアライズスループット `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s；デシリアライズスループット `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（2.5 万個の 3D 三角形）：シリアライズスループット `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s；デシリアライズスループット `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（500 個のネストされたプレイヤーデータ）：シリアライズスループット `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s；デシリアライズスループット `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（1 千件のエンティティ更新）：シリアライズスループット `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s；デシリアライズスループット `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### エンコードサイズと決定論的サマリー

- `log`（1万件の構造化ログ）：`icode` 351.4 KiB（359805 B、fnv64 `4656c3b0436bcfb2`）、`protobuf` 864.9 KiB（59.4%削減）、`json` 1.76 MiB（80.5%削減）
- `mesh`（2.5万個の3D三角形）：`icode` 1.00 MiB（1050106 B、fnv64 `cdc60e698f493558`）、`protobuf` 1.67 MiB（40.0%削減）、`json` 7.47 MiB（86.6%削減）
- `minecraft_savedata`（500個のネストされたプレイヤーデータ）：`icode` 168.1 KiB（172086 B、fnv64 `ccb4ad8c8fd59e6a`）、`protobuf` 599.2 KiB（72.0% 節約）、`json` 1.64 MiB（90.0% 節約）
- `mk48`（1000件のエンティティ更新）：`icode` 856.1 KiB（876601 B、fnv64 `379d8bf345a2631c`）、`protobuf` 1.75 MiB（52.2% 節約）、`json` 9.21 MiB（90.9% 節約）
