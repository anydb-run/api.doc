# blake3/bench

BLAKE3 密碼學雜湊與區塊子樹合併效能基準套件，量測跨目標吞吐量並與官方 Rust `blake3` 及 `b3_tree` 進行對比評測。

核心函式庫位於 [blake3](https://github.com/anydb-run/api/tree/main/blake3)，通用基準工具請見 [bench](https://github.com/anydb-run/api/tree/main/bench)。

## 執行方式

在 Native 或 Wasm-GC 環境下執行 release 基準測試（輸出 JSON 指標）：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

執行 Rust 對照組與 MoonBit 跨目標綜合評測：

```bash
bun ./blake3/bench/script/run.js
```

在本地預覽或產生對比 SVG 圖表，並執行熱點採樣與 WAT 分析：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## 評測項目

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：不同輸入規模下 `@blake3.hash` 的單次摘要吞吐量
- `hash_blocks_4m`：`@blake3.hash_blocks` 在大區塊負載上輸出全部子區塊雜湊所需的耗時
- `merge_root`：`@blake3.merge_root` 對子區塊摘要陣列執行 Merkle 樹合併所需的耗時
