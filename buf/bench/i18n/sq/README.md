# buf/bench

Kit standard për krahasimin e performancës së buffer-ëve të byte-ave me performancë të lartë dhe skanimin zero-copy, duke krahasuar [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` dhe `ReadBuf`) me `@buffer.Buffer` të bibliotekës standarde, `BytesView` dhe implementimet e analizës skalarë.

## Mënyra e ekzekutimit

Ekzekuto benchmark-in e versionit release në Native ose Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Ekzekuto përmes skriptit të benchmark-ut dhe nxirr grafikun krahasues ose analizoj pikat kryesore:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Projektet e vlerësimit

- `push_u32_le_4k` / `push_u64_le_4k`: Shkrim në grup i numrave të plotë pa shenjë 32-bitësh dhe 64-bitësh në renditje little-endian
- `push_bytes_64k` / `push_utf8_4k`: Shtimi i segmenteve të mëdha të byte-ave dhe shkrimi i kodimit të vargjeve ASCII/UTF-8
- `frame_mux_4k`: Shkrimi i multipleksimit të paketave binare me shumë frame, duke mbushur pas gjatësinë (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Skanimi i shpejtë me `ReadBuf` i byte-it të vetëm (`\n`) dhe i karakterit të rreshtit të ri (`\r\n`)
- `parse_i64_64x18`: Analiza në grup e numrave të plotë dhjetorë ASCII me `ReadBuf::parse_ascii_int64`
