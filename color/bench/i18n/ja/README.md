# color/bench

RGB/RGBA と YUV420 のカラー空間変換性能ベンチマークスイート。[color](https://github.com/anydb-run/api/tree/main/color) のエンコード・デコードスループットを測定し、`libwebp` の C ネイティブ参照実装と比較します。

## 実行方法

Native または Wasm-GC 環境で MoonBit ベンチマークを実行：

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` の C 参照プログラムをコンパイル・実行し、MoonBit の比較ベンチマークを実行：

```bash
bun ./color/bench/script/run.js
```

比較 SVG チャートのプレビューまたは生成、および性能プロファイリングの実行：

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## 評価項目

- `rgb_to_yuv_512`：中解像度（512×384）の RGB24 から YUV420 プレーンへのエンコード
- `rgba_to_yuv_1080p`：フル HD（1920×1080）の RGBA32 から YUV420 プレーンへのエンコード
- `yuv_to_rgb_512`：中解像度（512×384）の YUV420 から RGB24 への復元
- `yuv_to_rgba_1080p`：フル HD（1920×1080）の YUV420 から RGBA32 への復元
