# buf/bench

Alte rapida bajta bufera kaj nulkopia skana bazpunkta kompleto, kiu komparas [buf](https://github.com/anydb-run/api/tree/main/buf)（`ByteBuf` kaj `ReadBuf`）kun la normbibliotekaj `@buffer.Buffer`, `BytesView` kaj skalaraj analizaj implementoj.

## Maniero ruli

Rulu la bazpunktojn en liberiga modulo sub Native aŭ Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Rulu per la bazpunkta skripto kaj eldonu komparajn diagramojn aŭ profilu la varmpunktojn:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Taksindoj

- `push_u32_le_4k` / `push_u64_le_4k`: amasa skribo de malgrand-endaj 32-bitaj kaj 64-bitaj sensignaj entjeroj
- `push_bytes_64k` / `push_utf8_4k`: aldono de grandaj bajtaj tranĉaĵoj kaj skribo de enkoditaj ASCII/UTF-8-ĉenoj
- `frame_mux_4k`: skribo de plurkadraj binaraj pakoj kun longo-remplenigo（`patch_uint32_le`）
- `find_byte_4k` / `find_crlf_4k`: rapidskano de unuobita signo（`\n`）kaj linifino（`\r\n`）per `ReadBuf`
- `parse_i64_64x18`: amasa analizo de ASCII-decimalaj entjeroj per `ReadBuf::parse_ascii_int64`
