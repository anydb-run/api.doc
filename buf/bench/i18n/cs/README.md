# buf/bench

Sada benchmarků pro vysoký výkon bytového bufferu a skenování s nulovou kopií. Porovnává [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` a `ReadBuf`) se standardní knihovnou `@buffer.Buffer`, `BytesView` a implementacemi skalárního rozboru.

## Spuštění

Spuštění release benchmarku v prostředí Native nebo Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Spuštění pomocí benchmarkového skriptu s výstupem porovnávacích grafů nebo analýzou výkonnostních vrcholů:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Testované položky

- `push_u32_le_4k` / `push_u64_le_4k`: hromadný zápis 32bitových a 64bitových bez znaménka celých čísel v little-endian pořadí
- `push_bytes_64k` / `push_utf8_4k`: přidání velkých bytových řezů a zápis kódovaných ASCII/UTF-8 řetězců
- `frame_mux_4k`: zápis multiplexovaných binárních paketů s více rámečky a doplněním délky (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: vysokorychlostní skenování pomocí `ReadBuf` pro jeden byte (`\n`) a ukončení řádku (`\r\n`)
- `parse_i64_64x18`: hromadný rozbor ASCII desetinných celých čísel pomocí `ReadBuf::parse_ascii_int64`
