# buf/bench

Kîtê benchmarkê ya bufferên byteyan ên performansa bilind û skanîna bê-koopî, ku [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` û `ReadBuf`) bi pirtûkxaneya standard `@buffer.Buffer`, `BytesView` û pêkanînên parskirina skaler re berawird dike.

## Awayê xebitandinê

Di bin Native an Wasm-GC de benchmarka releaseê bixebitînin:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Bi skripta benchmarkê bixebitînin û nexşeyên berawirdkirinê an xalên germ ên analîzê derxin:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Projeyên nirxandinê

- `push_u32_le_4k` / `push_u64_le_4k`: Bi komî nivîsandina jimareyên tam ên bêîşaret ên 32-bit û 64-bit bi rêza little-endian
- `push_bytes_64k` / `push_utf8_4k`: Zêdekirina parçeyên byteyan ên mezin û nivîsandina kodkirina rêzikan a ASCII/UTF-8
- `frame_mux_4k`: Nivîsandina pir-çarçoveyî ya pakêtên binary bi paşvekirina dirêjahiyê (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Skanîna bilez a `ReadBuf` ya byteyek (`\n`) û nîşana rêza nû (`\r\n`)
- `parse_i64_64x18`: Bi `ReadBuf::parse_ascii_int64` komî parskirina jimareyên tam ên dehanî yên ASCII
