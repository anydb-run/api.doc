# buf/bench

Benchmark-sæt til højtydende bytebuffere og zero-copy-scanning, der sammenligner [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` og `ReadBuf`) med standardbibliotekets `@buffer.Buffer`, `BytesView` samt skalarparsningsimplementeringer.

## Sådan køres det

Kør release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Kør den via benchmark-scriptet og udskriv sammenligningsdiagrammer eller profiler for hotspots:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Evaluerede emner

- `push_u32_le_4k` / `push_u64_le_4k`: Batchindskrivning af lille-endian 32-bit og 64-bit unsigned heltal
- `push_bytes_64k` / `push_utf8_4k`: Tilføjelse af store byteslices samt indskrivning af kodede ASCII/UTF-8-streng
- `frame_mux_4k`: Multiplexet indskrivning af binære pakker med flere frames og efterfølgende udfyldning af længden (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Højhastighedsscanning i `ReadBuf` af ét enkelt byte (`\n`) samt linjeskift (`\r\n`)
- `parse_i64_64x18`: Batchparsning af ASCII-tal i decimalformat med `ReadBuf::parse_ascii_int64`
