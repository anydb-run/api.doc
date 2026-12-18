# buf/bench

Set de benchmark-uri pentru buffere de biți de înaltă performanță și scanare fără copiere, care compară [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` și `ReadBuf`) cu `@buffer.Buffer` din biblioteca standard, `BytesView` și implementările de analiză scalară.

## Mod de rulare

Rulați benchmark-urile în modul release pe Native sau Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Rulați prin scriptul de benchmark pentru a genera diagrame comparative sau a analiza punctele critice:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Proiecte evaluate

- `push_u32_le_4k` / `push_u64_le_4k`: scriere în masă a numerelor întregi fără semn de 32 și 64 de biți în ordinea little-endian
- `push_bytes_64k` / `push_utf8_4k`: adăugarea de felii mari de biți și scrierea prin codificare a șirurilor ASCII/UTF-8
- `frame_mux_4k`: scriere multiplex a pachetelor binare cu cadre, cu completare ulterioară a lungimii (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: scanare rapidă în `ReadBuf` pentru un singur byte (`\n`) și secvența de linie nouă (`\r\n`)
- `parse_i64_64x18`: analiză în masă a numerelor întregi zecimale ASCII prin `ReadBuf::parse_ascii_int64`
