# buf/bench

Isang high-performance na byte buffer at zero-copy scanning benchmark suite na naghahambing sa [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` at `ReadBuf`) sa standard library na `@buffer.Buffer`, `BytesView`, at mga implementasyon para sa scalar parsing.

## Paraan ng pagpapatakbo

Patakbuhin ang release benchmark sa ilalim ng Native o Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Patakbuhin gamit ang benchmark script para mag-output ng comparison chart o i-profile ang mga hot spot:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Mga sinusuring item

- `push_u32_le_4k` / `push_u64_le_4k`: Maramihang pagsulat ng mga little-endian na 32-bit at 64-bit na unsigned integer
- `push_bytes_64k` / `push_utf8_4k`: Pag-append ng malalaking byte slice at pagsulat ng ASCII/UTF-8 string encoding
- `frame_mux_4k`: Maramihang pagsulat ng binary packet na may maraming frame, kasama ang pag-backfill ng haba (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Mabilis na pag-scan sa `ReadBuf` para sa isang byte (`\n`) at newline (`\r\n`)
- `parse_i64_64x18`: Maramihang pag-parse ng mga ASCII decimal integer gamit ang `ReadBuf::parse_ascii_int64`
