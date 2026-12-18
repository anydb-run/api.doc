# color/bench

Performance benchmark suite for RGB/RGBA to YUV420 color space conversion, measuring encoding and decoding throughput of [color](https://github.com/anydb-run/api/tree/main/color) and comparing against the `libwebp` C native reference implementation.

## How to Run

Run MoonBit benchmarks under Native or Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compile and run the `libwebp` C reference program and execute the MoonBit comparison benchmark:

```bash
bun ./color/bench/script/run.js
```

Preview or generate comparison SVG charts, and run performance profiling:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Benchmarks

- `rgb_to_yuv_512`: Medium-resolution (512×384) RGB24 to YUV420 planar encoding
- `rgba_to_yuv_1080p`: Full HD (1920×1080) RGBA32 to YUV420 planar encoding
- `yuv_to_rgb_512`: Medium-resolution (512×384) YUV420 to RGB24 decoding
- `yuv_to_rgba_1080p`: Full HD (1920×1080) YUV420 to RGBA32 decoding
