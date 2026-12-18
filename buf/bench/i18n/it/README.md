# buf/bench

Kit di benchmark per buffer di byte ad alte prestazioni e scansione zero-copy, che confronta [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` e `ReadBuf`) con `@buffer.Buffer` della libreria standard, `BytesView` e implementazioni di parsing scalare.

## Modalità di esecuzione

Eseguire i benchmark in release in ambiente Native o Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Eseguire tramite lo script di benchmark per generare grafici comparativi o analizzare i punti critici:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Progetti valutati

- `push_u32_le_4k` / `push_u64_le_4k`: scrittura in batch di interi senza segno a 32 e 64 bit in ordine little-endian
- `push_bytes_64k` / `push_utf8_4k`: aggiunta di grandi slice di byte e scrittura tramite codifica di stringhe ASCII/UTF-8
- `frame_mux_4k`: scrittura multiplexata di pacchetti binari multi-frame con riempimento della lunghezza (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: scansione ad alta velocità su `ReadBuf` per un singolo byte (`\n`) e per la coppia di fine riga (`\r\n`)
- `parse_i64_64x18`: parsing in batch di interi decimali ASCII tramite `ReadBuf::parse_ascii_int64`
