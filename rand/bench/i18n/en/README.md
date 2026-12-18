# rand/bench

A throughput benchmarking suite for pseudo-random number generators, comparing [rand](https://github.com/anydb-run/api/tree/main/rand) with MoonBit's standard library `@random.Rand::chacha8` and Rust's `fastrand`.

## How to Run

Run the release benchmarks under Native or Wasm-GC:

```bash
moon run --release --target native rand/bench
moon run --release --target wasm-gc rand/bench
```

Run the Rust `fastrand` control group and MoonBit's cross-target comprehensive evaluation:

```bash
bun ./rand/bench/script/run.js
```

Preview or generate comparison SVG charts, and run performance profiling:

```bash
bun ./rand/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js rand/bench
./tool/wat.js rand/bench
```

## Benchmark Items

- `u64_1m`: Throughput for generating uniform 64-bit unsigned integers (`uint64`)
- `u32_range_1m` / `u64_range_1m`: Unbiased bounded-range integer generation (`uint32_range` and `uint64_range`)
- `f64_1m` / `f32_1m`: Floating-point number generation within the unit interval (`double` and `float`)
- `fill_64k`: Batch-filling a 64 KiB byte array using `fill_fixedarray`
- `shuffle_10k`: In-place shuffling of a 10,000-element integer array using `shuffle`
