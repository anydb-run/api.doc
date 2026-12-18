# buf/bench

Benchmark-Suite für hochperformante Byte-Puffer und Zero-Copy-Scans, die [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` und `ReadBuf`) mit der Standardbibliothek `@buffer.Buffer`, `BytesView` sowie skalaren Parsing-Implementierungen vergleicht.

## Ausführung

Release-Benchmarks unter Native oder Wasm-GC ausführen:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Über das Benchmark-Skript ausführen und Vergleichsdiagramme oder Hotspot-Analysen generieren:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Bewertete Tests

- `push_u32_le_4k` / `push_u64_le_4k`: Stapelweises Schreiben von Little-Endian-32-Bit- und 64-Bit-unsigned-Integer-Werten
- `push_bytes_64k` / `push_utf8_4k`: Anhängen großer Byte-Slices sowie Schreiben von ASCII/UTF-8-String-Codierungen
- `frame_mux_4k`: Multiplex-Schreiben mehrerer Binär-Frames mit nachträglicher Längenrückführung (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Hochgeschwindigkeits-Scans in `ReadBuf` nach einem einzelnen Byte (`\n`) bzw. einem Zeilenumbruch (`\r\n`)
- `parse_i64_64x18`: Stapelweises Parsen von ASCII-dezimalen Ganzzahlen mit `ReadBuf::parse_ascii_int64`
