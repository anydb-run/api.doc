# ihash/bench

非密码学高速哈希与密钥流生成基准套件，将 [ihash](https://github.com/anydb-run/api/tree/main/ihash) 与 MoonBit 标准库 `Hasher` 及 Rust 参考实现对比吞吐量。

## 运行方式

在 Native 或 Wasm-GC 下运行 release 基准：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

运行 Rust 对照组与 MoonBit 跨目标综合评测：

```bash
bun ./ihash/bench/script/run.js
```

预览或生成对比 SVG 图表，以及运行性能剖析：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## 评测项目

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：不同输入字节长度下 `@ihash.hash64` 与标准库 `Hasher` 的摘要吞吐对比
- `stream_1m`：`@ihash.Stream::fill` 连续生成 1 MiB 伪随机密钥流的吞吐量
