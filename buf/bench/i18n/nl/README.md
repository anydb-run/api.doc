# buf/bench

Benchmarkpakket voor high-performance bytebuffers en zero-copy-scans, dat [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` en `ReadBuf`) vergelijkt met de standaardbibliotheek `@buffer.Buffer`, `BytesView` en scalaire parsing-implementaties.

## Uitvoeringswijze

Voer de release-benchmark uit onder Native of Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Voer de benchmark uit via het benchmarkscript en genereer een vergelijkingsgrafiek of profileer de hotspots:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Te evalueren onderdelen

- `push_u32_le_4k` / `push_u64_le_4k`: batchgewijs schrijven van ongetekende gehele getallen van 32 en 64 bit in little-endian
- `push_bytes_64k` / `push_utf8_4k`: toevoegen van grote byteslices en schrijven van ASCII/UTF-8-strings
- `frame_mux_4k`: multiplexen en schrijven van meerdere binaire pakketframes met achteraf invullen van de lengte (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: snelle scanning met `ReadBuf` voor één byte (`\n`) en een regeleinde (`\r\n`)
- `parse_i64_64x18`: batchgewijs ASCII-decimale gehele getallen parsen met `ReadBuf::parse_ascii_int64`
