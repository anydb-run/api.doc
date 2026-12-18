# blake3/bench

BLAKE3 暗号化ハッシュとチャンク・サブツリーマージの性能ベンチマークスイート。ターゲット横断のスループットを測定し、公式の Rust `blake3` および `b3_tree` と比較評価します。

コアライブラリは [blake3](https://github.com/anydb-run/api/tree/main/blake3) に、汎用ベンチマークツールは [bench](https://github.com/anydb-run/api/tree/main/bench) にあります。

## 実行方法

Native または Wasm-GC 環境で release ベンチマークを実行します（JSON 形式の指標を出力）：

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Rust 比較対照と MoonBit のターゲット横断総合評価を実行します：

```bash
bun ./blake3/bench/script/run.js
```

ローカルでプレビューまたは比較 SVG チャートを生成し、ホットスポットサンプリングと WAT 分析を実行します：

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## 評価項目

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`：異なる入力サイズにおける `@blake3.hash` の単一回ダイジェストスループット
- `hash_blocks_4m`：`@blake3.hash_blocks` が大規模ペイロードから全サブブロックハッシュを出力するのにかかる時間
- `merge_root`：`@blake3.merge_root` がサブブロックダイジェスト配列に対して Merkle ツリーマージを実行するのにかかる時間
