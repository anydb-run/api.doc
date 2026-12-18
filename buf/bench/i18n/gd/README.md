# buf/bench

Suite benchmark de bhucar-bhaidse àrd-choileanaidh le sgrùdadh gun leth-bhreac, a' dèanamh coimeas eadar [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` agus `ReadBuf`) agus `@buffer.Buffer`, `BytesView` àbhaisteach is coileanaidhean deasachaidh scalarach.

## Mar a chleachdar e

Cuir na benchmarks release an gnìomh fo Native no Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Cuir an sgriobt benchmark an gnìomh gus cairtean coimeis no sgrùdadh air na puingean as doimhne a thoirt a-mach:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Pròiseactan measaidh

- `push_u32_le_4k` / `push_u64_le_4k`: sgrìobhadh mòr-atharrachaidh de shlàn-àireamhan gun chomharra 32-bit is 64-bit ann an òrdugh little-endian
- `push_bytes_64k` / `push_utf8_4k`: cur sliseagan-baidse mòra ris is sgrìobhadh teacsa ASCII/UTF-8 air a chòdachadh
- `frame_mux_4k`: sgrìobhadh ioma-phacaid bhinèir le lìonadh fada air ais (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: sgrùdadh luath le `ReadBuf` airson aon bhaidse (`\n`) is comharra loidhne (`\r\n`)
- `parse_i64_64x18`: deasachadh mòr-atharrachaidh de shlàn-àireamhan deicimal ASCII le `ReadBuf::parse_ascii_int64`
