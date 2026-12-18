# ihash/bench

Isang benchmark suite para sa non-cryptographic high-speed hashing at key stream generation, na inihahambing ang throughput ng [ihash](https://github.com/anydb-run/api/tree/main/ihash) sa `Hasher` ng MoonBit standard library at sa reference implementation ng Rust.

## Paraan ng pagpapatakbo

Patakbuhin ang release benchmark sa Native o Wasm-GC:

```bash
moon run --release --target native ihash/bench
moon run --release --target wasm-gc ihash/bench
```

Patakbuhin ang Rust control group at ang cross-target comprehensive evaluation ng MoonBit:

```bash
bun ./ihash/bench/script/run.js
```

I-preview o i-generate ang comparison SVG chart, at patakbuhin ang performance profiling:

```bash
bun ./ihash/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js ihash/bench
./tool/wat.js ihash/bench
```

## Mga item sa evaluation

- `hash_16b` / `hash_64b` / `hash_256b` / `hash_1k` / `hash_16k` / `hash_1m`: paghahambing ng digest throughput sa pagitan ng `@ihash.hash64` at ng `Hasher` ng standard library sa iba't ibang haba ng input byte
- `stream_1m`: throughput ng `@ihash.Stream::fill` sa tuloy-tuloy na pagbuo ng 1 MiB na pseudo-random key stream
