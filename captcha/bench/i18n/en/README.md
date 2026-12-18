# captcha/bench

End-to-end performance benchmark suite for flowing-light particle point-selection captcha generation, particle rendering, WebP animation encoding, and click verification.

The core library is at [captcha](https://github.com/anydb-run/api/tree/main/captcha); see the performance evaluation section of the core library docs for comparison metrics.

## How to Run

Run the Native and Wasm-GC end-to-end benchmarks:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

Run the MoonBit vs. Rust end-to-end comparison benchmark and generate the results:

```bash
bun ./captcha/bench/script/run.js
```

Use sampling and disassembly tools to analyze hot functions:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Benchmark Items

- Full challenge generation: total time covering layout planning, sky-light interpolation, particle rendering, and WebP animation encoding
- Particle rendering only: isolate timing statistics for `targets` layout and per-frame particle and background compositing
- Target derivation only: measure pure BLAKE3 and WyRand coordinate derivation time
- Click verification: evaluate storage consumption and circular-region hit-verification time
