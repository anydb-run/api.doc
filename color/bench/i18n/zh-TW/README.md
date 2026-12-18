# color/bench

RGB/RGBA 與 YUV420 色彩空間轉換效能基準套件，量測 [color](https://github.com/anydb-run/api/tree/main/color) 的編碼與解碼吞吐量，並與 `libwebp` C 原生參考實作對比。

## 執行方式

在 Native 或 Wasm-GC 環境下執行 MoonBit 基準測試：

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

編譯並執行 `libwebp` C 參考程式，再執行 MoonBit 對比基準測試：

```bash
bun ./color/bench/script/run.js
```

預覽或產生對比 SVG 圖表，以及執行效能剖析：

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## 評測項目

- `rgb_to_yuv_512`：中等解析度（512×384）RGB24 轉 YUV420 平面編碼
- `rgba_to_yuv_1080p`：全高清（1920×1080）RGBA32 轉 YUV420 平面編碼
- `yuv_to_rgb_512`：中等解析度（512×384）YUV420 轉 RGB24 還原
- `yuv_to_rgba_1080p`：全高清（1920×1080）YUV420 轉 RGBA32 還原
