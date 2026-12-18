# rand/bench

伪随机数生成器吞吐基准套件，将 [rand](https://github.com/anydb-run/api/tree/main/rand) 与 MoonBit 标准库 `@random.Rand::chacha8` 及 Rust `fastrand` 进行横向对比。

## 运行方式

在 Native 或 Wasm-GC 下运行 release 基准：

```bash
moon run --release --target native rand/bench
moon run --release --target wasm-gc rand/bench
```

运行 Rust `fastrand` 对照组与 MoonBit 跨目标综合评测：

```bash
bun ./rand/bench/script/run.js
```

预览或生成对比 SVG 图表，以及运行性能剖析：

```bash
bun ./rand/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js rand/bench
./tool/wat.js rand/bench
```

## 评测项目

- `u64_1m`：`uint64` 均匀 64 位无符号整数生成吞吐
- `u32_range_1m` / `u64_range_1m`：无偏有界范围整数生成（`uint32_range` 与 `uint64_range`）
- `f64_1m` / `f32_1m`：单位区间浮点数生成（`double` 与 `float`）
- `fill_64k`：`fill_fixedarray` 批量填充 64 KiB 字节数组
- `shuffle_10k`：`shuffle` 对一万元素整数数组执行原地洗牌
