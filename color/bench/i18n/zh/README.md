# color/bench

RGB/RGBA 与 YUV420 色彩空间转换性能基准套件，测量 [color](https://github.com/anydb-run/api/tree/main/color) 的编码与解码吞吐量，并与 `libwebp` C 原生参考实现对比。

## 运行方式

在 Native 或 Wasm-GC 下运行 MoonBit 基准：

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

编译运行 `libwebp` C 参考程序并执行 MoonBit 对比基准：

```bash
bun ./color/bench/script/run.js
```

预览或生成对比 SVG 图表，以及运行性能剖析：

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## 评测项目

- `rgb_to_yuv_512`：中等分辨率（512×384）RGB24 转 YUV420 平面编码
- `rgba_to_yuv_1080p`：全高清（1920×1080）RGBA32 转 YUV420 平面编码
- `yuv_to_rgb_512`：中等分辨率（512×384）YUV420 转 RGB24 还原
- `yuv_to_rgba_1080p`：全高清（1920×1080）YUV420 转 RGBA32 还原
