# buf/bench

Sraith bhunlíne ardchumasacha do bhafair baití agus do scanaireacht nialas-cóipeála, ag cur [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` agus `ReadBuf`) i gcomparáid le `@buffer.Buffer` agus `BytesView` ón leabharlann chaighdeánach, in éineacht le realtaí parsála tairisigh.

## Conas é a rith

Rith bunlíneacha `release` faoi Native nó Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Rith trí script na mbunlíne agus táirg grafanna comparáide nó anailís ar phointí teo:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Táscairí measúnaithe

- `push_u32_le_4k` / `push_u64_le_4k`: scriobh slánuimhreacha neamhshíntiúsa 32-bite agus 64-bite i bhfoirm little-endian i nbaile
- `push_bytes_64k` / `push_utf8_4k`: cur sleamhnán mór baití leis agus scríobh sreanga ASCII/UTF-8 isteach trí chódú
- `frame_mux_4k`: ilscríobh pacáistí binnéireachta ilfhráma le fillte fada (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: scanadh ardluais `ReadBuf` ar bhait aonair (`\n`) agus ar chríochlíne (`\r\n`)
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` chun slánuimhreacha deiciméadacha ASCII a pharsáil i nbaile
