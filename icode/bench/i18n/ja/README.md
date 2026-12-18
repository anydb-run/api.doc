# icode/bench

MoonBit シリアライズベンチマークスイート。同一のデータセット内で `icode`、`moonbitlang/protobuf` および標準ライブラリ `@json` のパフォーマンスとサイズを比較します。

## テストデータセット

- `log`：1万件の構造化アクセスログ
- `mesh`：2.5万個の3D三角形頂点メッシュ
- `minecraft_savedata`：500個の深層ネストされたプレイヤーセーブデータ
- `mk48`：1千件のリアルタイムエンティティおよび地形更新フレーム

## 評価の実行

Native と Wasm-GC でそれぞれ release ベンチマークを実行します：

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

すべてのエンコード・デコード往復検証と `@bench` スモークテストを実行します：

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## パフォーマンスプロファイリングとチャート生成

Native Time Profiler のホットスポットサンプルを収集します（macOS `xctrace`）：

```bash
moon run --release --target native --profile icode/bench
```

Wasm-GC のテキスト中間コード（WAT）をエクスポートし、インライン化と境界チェックを分析します：

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

3ライブラリ比較 SVG チャートをローカルでプレビューするかアップロードし、評価ドキュメントを更新します：

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
