# webp/bench

WebP encoding/decoding performance benchmark and `libwebp` bidirectional consistency validation suite, measuring Native and Wasm-GC performance on ARM64 (Apple M2 Max) and x86_64 (AMD Ryzen AI Max+ 395) across lossy, lossless, transparent-channel, and animated scenarios.

The core library is located at [webp](https://atomgit.com/anydb/api/tree/main/webp); refer to the performance evaluation section in the core library documentation for comparison metrics.

## How to Run

Run Native and Wasm-GC encoding/decoding throughput benchmarks:

```bash
./native.release.js webp/bench
./wasm.gc.release.js webp/bench
```

Run `libwebp` bidirectional consistency validation and cross-language comparative evaluation:

```bash
bun ./webp/bench/script/run.js
```

Use sampling and disassembly tools to analyze hotspots and execution time:

```bash
./tool/prof.js webp/bench
./tool/wat.js webp/bench
```

## Benchmark Datasets

- `photo` (RGB8): Contains linear gradients and high-frequency ripples; tests lossy VP8 and lossless VP8L
- `ui` (RGBA8): Includes solid-color panels, transparent shadows, and gradient elements; tests `VP8X + ALPH + VP8` and lossless palette compression
- `anim_lossy`: A sequence of dynamic light-spot gradients; tests `AnimEncoder` delta cropping and `AnimDecoder` frame-by-frame composition
- `anim_lossless`: A sequence of locally moving blocks; tests lossless animation encoding and reconstruction
