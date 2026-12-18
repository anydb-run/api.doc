# ihash/bench

Non-cryptographic high-speed hashing and keystream generation benchmark suite, comparing [ihash](https://github.com/anydb-run/api/tree/main/ihash) against the MoonBit standard library `Hasher` and a Rust reference implementation for throughput.

## How to Run

Run release benchmarks under Native or Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Run the Rust control group and MoonBit cross-target comprehensive evaluation:

```bash
bun ./ihash/bench/script/run.js
```

Preview or generate comparative SVG charts, and run performance profiling:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Benchmarks

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: Digest throughput comparison of `@ihash.hash64` vs. the standard library `Hasher` at various input byte lengths
- `stream_1m`: Throughput of `@ihash.Stream::fill` generating a continuous 1 MiB pseudo-random keystream
