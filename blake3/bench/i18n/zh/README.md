# blake3/bench

BLAKE3 密码学哈希与分块子树归并性能基准套件，测量跨目标吞吐量并与官方 Rust `blake3` 及 `b3_tree` 对比评测。

核心库位于 [blake3](https://github.com/anydb-run/api/tree/main/blake3)，通用基准工具见 [bench](https://github.com/anydb-run/api/tree/main/bench)。

## 运行方式

在 Native 或 Wasm-GC 下运行 release 基准（输出 JSON 指标）：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

运行 Rust 对照组与 MoonBit 跨目标综合评测：

```bash
bun ./blake3/bench/script/run.js
```

本地预览或生成对比 SVG 图表，以及运行热点采样与 WAT 分析：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## 评测项目

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：不同输入规模下的 `@blake3.hash` 单次摘要吞吐量
- `hash_blocks_4m`：`@blake3.hash_blocks` 在大块载荷上输出全部子块哈希的耗时
- `merge_root`：`@blake3.merge_root` 对子块摘要数组执行 Merkle 树归并的耗时
