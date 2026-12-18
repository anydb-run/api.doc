# buf/bench

Hoëprestasie-baie-buffer- en nul-kopie-skandeer-benchmarkpakket wat [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` en `ReadBuf`) vergelyk met die standaardbiblioteek se `@buffer.Buffer`, `BytesView` en skalêre parsingsimplementasies.

## Uitvoering

Voer die vrystelling-benchmark onder Native of Wasm-GC uit:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Voer dit met die benchmarkskrip uit en lewer vergelykingsgrafieke of ontleed die warmplekke:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Evaluatoritems

- `push_u32_le_4k` / `push_u64_le_4k`: Grootskaalse skryf van klein-einde-geordende 32-bit en 64-bit ongetekende heelgetalle
- `push_bytes_64k` / `push_utf8_4k`: Byvoeging van groot bytesnitte en skryf van ASCII/UTF-8-tekensketrings
- `frame_mux_4k`: Multi-raam binêre pakketmuksepskryf met lengte-terugvulling (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Hoëspoed-skandering van 'n enkele teken (`\n`) en regeleinde (`\r\n`) met `ReadBuf`
- `parse_i64_64x18`: Grootskaalse parsing van ASCII-desimale heelgetalle met `ReadBuf::parse_ascii_int64`
