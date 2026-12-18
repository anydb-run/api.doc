# buf/bench

A high-performance byte buffer and zero-copy scanning benchmark suite comparing [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` and `ReadBuf`) against the standard library's `@buffer.Buffer`, `BytesView`, and scalar parsing implementations.

## How to Run

Run the release benchmark under Native or Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Run via the benchmark script and output comparison charts or profile hotspots:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Benchmark Items

- `push_u32_le_4k` / `push_u64_le_4k`: batch writing of little-endian 32-bit and 64-bit unsigned integers
- `push_bytes_64k` / `push_utf8_4k`: appending large byte slices and writing ASCII/UTF-8 string encodings
- `frame_mux_4k`: multiplexed writing of multi-frame binary packets with length back-patching (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: high-speed scanning in `ReadBuf` for a single byte (`\n`) and for the line break sequence (`\r\n`)
- `parse_i64_64x18`: batch parsing of ASCII decimal integers with `ReadBuf::parse_ascii_int64`
