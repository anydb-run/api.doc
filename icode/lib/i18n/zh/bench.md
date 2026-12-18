基于 [rust_serialization_benchmark](https://github.com/djkoloski/rust_serialization_benchmark) 的四组数据集（`log`、`mesh`、`minecraft_savedata`、`mk48`），在 Native（Apple M2 Max）与 Wasm-GC（moonrun release）下，将 `icode` 与官方 `moonbitlang/protobuf` 及标准库 `@json` 对比：

- 相对 `moonbitlang/protobuf`：双目标序列化几何平均吞吐提升 16.5x，反序列化提升 10.8x，原始体积减小 57.5%
- 相对 `core/json`：双目标序列化几何平均吞吐提升 23.6x，反序列化提升 28.8x，原始体积减小 87.6%

![MoonBit 序列化与反序列化吞吐对比（Native 与 Wasm-GC）](https://x-0.kdns.fr/pNnV0mAMFUZeQmj02Wd-w1zlT28udogQNcgghbhxstU)

![MoonBit 编码体积对比（icode、moonbitlang/protobuf、JSON）](https://x-0.kdns.fr/Oil5uJunJTp8szeAyK96tAqZzGiJ97zsd8gaSXTBRww)

### Native（Apple M2 Max · aarch64 · SIMD）

- 相对 `moonbitlang/protobuf` 几何平均吞吐提升：序列化 31.0x，反序列化 8.9x
- 相对 `core/json` 几何平均吞吐提升：序列化 33.1x，反序列化 26.7x

- `log`（1 万条结构化日志）：序列化吞吐 `icode` 2.34k ops/s / `protobuf` 56.3 ops/s / `json` 106 ops/s；反序列化吞吐 `icode` 1.84k ops/s / `protobuf` 187 ops/s / `json` 81.9 ops/s
- `mesh`（2.5 万个 3D 三角形）：序列化吞吐 `icode` 749 ops/s / `protobuf` 38.8 ops/s / `json` 17.4 ops/s；反序列化吞吐 `icode` 823 ops/s / `protobuf` 80.1 ops/s / `json` 20.0 ops/s
- `minecraft_savedata`（500 个嵌套玩家档案）：序列化吞吐 `icode` 2.96k ops/s / `protobuf` 64.8 ops/s / `json` 97.2 ops/s；反序列化吞吐 `icode` 1.95k ops/s / `protobuf` 189 ops/s / `json` 79.5 ops/s
- `mk48`（1 千条实体更新）：序列化吞吐 `icode` 657 ops/s / `protobuf` 26.2 ops/s / `json` 15.8 ops/s；反序列化吞吐 `icode` 311 ops/s / `protobuf` 51.7 ops/s / `json` 13.9 ops/s

### Wasm-GC（moonrun · release）

- 相对 `moonbitlang/protobuf` 几何平均吞吐提升：序列化 8.8x，反序列化 13.0x
- 相对 `core/json` 几何平均吞吐提升：序列化 16.8x，反序列化 31.1x

- `log`（1 万条结构化日志）：序列化吞吐 `icode` 673 ops/s / `protobuf` 63.9 ops/s / `json` 80.5 ops/s；反序列化吞吐 `icode` 962 ops/s / `protobuf` 109 ops/s / `json` 64.5 ops/s
- `mesh`（2.5 万个 3D 三角形）：序列化吞吐 `icode` 346 ops/s / `protobuf` 54.3 ops/s / `json` 11.9 ops/s；反序列化吞吐 `icode` 551 ops/s / `protobuf` 39.9 ops/s / `json` 12.0 ops/s
- `minecraft_savedata`（500 个嵌套玩家档案）：序列化吞吐 `icode` 900 ops/s / `protobuf` 81.2 ops/s / `json` 81.0 ops/s；反序列化吞吐 `icode` 2.00k ops/s / `protobuf` 101 ops/s / `json` 57.5 ops/s
- `mk48`（1 千条实体更新）：序列化吞吐 `icode` 253 ops/s / `protobuf` 31.2 ops/s / `json` 8.7 ops/s；反序列化吞吐 `icode` 309 ops/s / `protobuf` 25.8 ops/s / `json` 7.9 ops/s

### 编码体积与确定性摘要

- `log`（1 万条结构化日志）：`icode` 351.4 KiB（359805 B，fnv64 `4656c3b0436bcfb2`），`protobuf` 864.9 KiB（节省 59.4%），`json` 1.76 MiB（节省 80.5%）
- `mesh`（2.5 万个 3D 三角形）：`icode` 1.00 MiB（1050106 B，fnv64 `cdc60e698f493558`），`protobuf` 1.67 MiB（节省 40.0%），`json` 7.47 MiB（节省 86.6%）
- `minecraft_savedata`（500 个嵌套玩家档案）：`icode` 168.1 KiB（172086 B，fnv64 `ccb4ad8c8fd59e6a`），`protobuf` 599.2 KiB（节省 72.0%），`json` 1.64 MiB（节省 90.0%）
- `mk48`（1 千条实体更新）：`icode` 856.1 KiB（876601 B，fnv64 `379d8bf345a2631c`），`protobuf` 1.75 MiB（节省 52.2%），`json` 9.21 MiB（节省 90.9%）
