# blake3/bench

BLAKE3 cryptographic hashing and chunked subtree merging performance benchmark suite, measuring cross-target throughput and comparing against the official Rust `blake3` and `b3_tree` implementations.

The core library is located at [blake3](https://github.com/anydb-run/api/tree/main/blake3); see [bench](https://github.com/anydb-run/api/tree/main/bench) for the general-purpose benchmarking tools.

## How to Run

Run the release benchmark under Native or Wasm-GC (outputs JSON metrics):

```bash
moon run --release --target native blake3/bench
moon run --release --target wasm-gc blake3/bench
```

Run the Rust control group and MoonBit cross-target comprehensive evaluation:

```bash
bun ./blake3/bench/script/run.js
```

Preview or generate comparison SVG charts locally, and run hotspot sampling and WAT analysis:

```bash
bun ./blake3/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js blake3/bench
./tool/wat.js blake3/bench
```

## Benchmark Items

- `hash_64b` / `hash_1k` / `hash_16k` / `hash_64k` / `hash_1m` / `hash_4m`: single-digest throughput of `@blake3.hash` at varying input sizes
- `hash_blocks_4m`: time taken for `@blake3.hash_blocks` to emit all subblock hashes over a large payload
- `merge_root`: time taken for `@blake3.merge_root` to perform Merkle tree merging on an array of subblock digests
