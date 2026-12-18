# color/bench

Performance benchmark suite para sa color space conversion ng RGB/RGBA at YUV420, sinusukat ang encoding at decoding throughput ng [color](https://github.com/anydb-run/api/tree/main/color), at ikinukumpara sa `libwebp` C native reference implementation.

## Paraan ng Pagpapatakbo

Patakbuhin ang MoonBit benchmark sa ilalim ng Native o Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

I-compile at patakbuhin ang `libwebp` C reference program, at isagawa ang MoonBit comparison benchmark:

```bash
bun ./color/bench/script/run.js
```

Pakitingan o buuin ang comparison SVG chart, at patakbuhin ang performance profiling:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Mga Item na Sinusuri

- `rgb_to_yuv_512`: Medium resolution (512×384) na pag-encode mula sa RGB24 patungong YUV420 plane
- `rgba_to_yuv_1080p`: Full HD (1920×1080) na pag-encode mula sa RGBA32 patungong YUV420 plane
- `yuv_to_rgb_512`: Medium resolution (512×384) na pag-decode mula sa YUV420 patungong RGB24
- `yuv_to_rgba_1080p`: Full HD (1920×1080) na pag-decode mula sa YUV420 patungong RGBA32
