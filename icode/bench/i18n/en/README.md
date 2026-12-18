# icode/bench

MoonBit serialization benchmark suite comparing the performance and size of `icode`, `moonbitlang/protobuf`, and the standard library `@json` on the same datasets.

## Test Datasets

- `log`: 10,000 structured access log entries
- `mesh`: 25,000 3D triangle vertex meshes
- `minecraft_savedata`: 500 deeply nested player save files
- `mk48`: 1,000 real-time entity and terrain update frames

## Running the Evaluation

Run release benchmarks under Native and Wasm-GC respectively:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

Run all round-trip encode/decode validations and `@bench` smoke tests:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## Performance Profiling and Chart Generation

Collect hot-spot samples from the Native Time Profiler (macOS `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

Export Wasm-GC text intermediate code (WAT) to analyze inlining and bounds checks:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

Preview locally or upload the SVG chart comparing all three libraries, then update the evaluation docs:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
