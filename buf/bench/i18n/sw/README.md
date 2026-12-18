# buf/bench

Seti ya vipimo vya mbafu ya byte yenye ufanisi mkubwa na ukaguzi wa zero-copy, ikilinganisha [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` na `ReadBuf`) na `@buffer.Buffer` ya maktaba sanifu, `BytesView` pamoja na utekelezaji wa uchanganuzi wa scalar.

## Jinsi ya kuendesha

Endesha vipo vya release chini ya Native au Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Endesha kwa kutumia skripti ya vipimo na uchapie mchoro wa kulinganisha au uchanganue sehemu zenye gharama kubwa zaidi:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Vipimo

- `push_u32_le_4k` / `push_u64_le_4k`: Kuandika kwa wingi namba kamili zisizo na alama za bit 32 na 64 katika mpangilio wa little-endian
- `push_bytes_64k` / `push_utf8_4k`: Kuongeza sehemu kubwa ya byte na kuandika mfuatano ulio-encode kwa ASCII/UTF-8
- `frame_mux_4k`: Kuandika kwa multiplexing ya kifurushi cha binary chenye fremu nyingi, huku urefu ukijazwa baadaye (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf` ukaguzi wa kasi wa byte moja (`\n`) na mstari mpya (`\r\n`)
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` uchanganuzi wa wingi wa namba kamili za ASCII za msingi 10
