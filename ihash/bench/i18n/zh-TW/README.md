# ihash/bench

非密碼學高速雜湊與密鑰流生成基準套件，將 [ihash](https://github.com/anydb-run/api/tree/main/ihash) 與 MoonBit 標準庫 `Hasher` 及 Rust 參考實作比較吞吐量。

## 運行方式

在 Native 或 Wasm-GC 下運行 release 基準：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

運行 Rust 對照組與 MoonBit 跨目標綜合評測：

```bash
bun ./ihash/bench/script/run.js
```

預覽或生成對比 SVG 圖表，以及運行效能剖析：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## 評測項目

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：不同輸入位元組長度下 `@ihash.hash64` 與標準庫 `Hasher` 的摘要吞吐量比較
- `stream_1m`：`@ihash.Stream::fill` 連續生成 1 MiB 偽隨機密鑰流的吞吐量
