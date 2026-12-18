# buf/bench

Benchmarkpakke for høgpresterande bytebuffrar og nullkopi-skanning, som samanliknar [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` og `ReadBuf`) med standardbiblioteka `@buffer.Buffer`, `BytesView` og skalarparsetilhøyringar.

## Korleis køyre

Køyre release-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Køyre benchmarkskriptet for å generere samanlikningsdiagram eller profilere flaskehalsar:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Evalueringspunkt

- `push_u32_le_4k` / `push_u64_le_4k`: Massevis skriving av litle-endian 32-bits og 64-bits ulåste heiltal
- `push_bytes_64k` / `push_utf8_4k`: Leggje til store byteblokkar og kodered skrive av ASCII/UTF-8-teiknrekkjer
- `frame_mux_4k`: Multiplekse skriving av fleire binære rammepakkar med lengderetthet (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Høgskundig `ReadBuf`-skanning av eitt byte (`\n`) og radbrytingsteken (`\r\n`)
- `parse_i64_64x18`: Massevis parset av ASCII-desimale heiltal med `ReadBuf::parse_ascii_int64`
