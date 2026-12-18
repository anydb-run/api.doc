# buf/bench

Benchmarkssuite för högpresterande bytebuffertar och nollkopierad skanning, som jämför [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` och `ReadBuf`) med standardbibliotekets `@buffer.Buffer`, `BytesView` samt skalärparseringsimplementationer.

## Körning

Kör release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Kör med benchmarkskriptet för att generera jämförelsegrafer eller analysera prestandaflaskhalsar:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Testmoment

- `push_u32_le_4k` / `push_u64_le_4k`: Massinskrivning av little-endian 32-bitars respektive 64-bitars osignerade heltal
- `push_bytes_64k` / `push_utf8_4k`: Tillägg av stora byte-slices samt kodad inskrivning av ASCII/UTF-8-strängar
- `frame_mux_4k`: Multiplexad inskrivning av binära paket i flera ramar med efterföljande fyllning av längdfält (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Högprestandaskanning med `ReadBuf` av enskilda byte (`\n`) respektive radbrytningar (`\r\n`)
- `parse_i64_64x18`: Massparsning av ASCII-tiotalsheltal med `ReadBuf::parse_ascii_int64`
