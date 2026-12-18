# buf/bench

Høytytende bytebuffer- og nullkopi-skannings-benchmark-suitt som sammenligner [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` og `ReadBuf`) med standardbibliotekets `@buffer.Buffer`, `BytesView` og skalarparsingsimplementasjoner.

## Kjøremåte

Kjør release-benchmark under Native eller Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Kjør benchmarkskriptet for å produsere sammenligningsdiagrammer eller profilere hot spots:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Evalueringspunkter

- `push_u32_le_4k` / `push_u64_le_4k`: Batch-skrift av 32-biters og 64-biters ufirmerte heiltal i little-endian
- `push_bytes_64k` / `push_utf8_4k`: Tilføying av store bytesnitt og kodingsskrift av ASCII/UTF-8-strenger
- `frame_mux_4k`: Multipleksert skrift av flerbinsære rammepakker med lengdeinnfylling (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Høychass-skanning i `ReadBuf` etter enkeltbyte (`\n`) og radbryter (`\r\n`)
- `parse_i64_64x18`: Batch-parsing av ASCII-desimale heiltal via `ReadBuf::parse_ascii_int64`
