# ihash/bench

非暗号学的高速ハッシュおよびキーストリーム生成のベンチマークスイートで、[ihash](https://github.com/anydb-run/api/tree/main/ihash) を MoonBit 標準ライブラリの `Hasher` および Rust 参照実装とスループット比較する。

## 実行方法

Native または Wasm-GC 環境で release 版のベンチマークを実行：

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Rust の対照グループと MoonBit のクロスターゲット総合評価を実行：

```bash
bun ./ihash/bench/script/run.js
```

比較 SVG グラフをプレビューまたは生成し、パフォーマンスプロファイリングを実行：

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## 評価項目

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`：入力バイト長を変化させた場合の `@ihash.hash64` と標準ライブラリ `Hasher` のダイジェストスループット比較
- `stream_1m`：`@ihash.Stream::fill` による 1 MiB の疑似ランダムキーストリームの連続生成スループット
