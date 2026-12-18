# buf/bench

Viðmiðunarsafn fyrir háhraða byte-buffur og núllafritunarskönun, sem ber [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` og `ReadBuf`) saman við `@buffer.Buffer` og `BytesView` í staðalbókasafninu, auk skalarútreikningsútfærslna.

## Keyrsluaðferð

Keyrðu release-viðmiðun undir Native eða Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Keyrðu með viðmiðunarskriftunni og gefðu út samanburðargraf eða greindi flöskuhálsum:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Matsefni

- `push_u32_le_4k` / `push_u64_le_4k`: Hópfærsla á 32-bita og 64-bita ómerktum heiltölum í lítill-enduðri röð
- `push_bytes_64k` / `push_utf8_4k`: Viðfæðsla stórra byte-sneiða og skráning með ASCII/UTF-8-strengjamerkingu
- `frame_mux_4k`: Fjönotkunarskráning margra binærra ramma með eftirfylgjandi lengdarfyllingu (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: Hráskönun á einum byte (`\n`) og línuskiljum (`\r\n`) með `ReadBuf`
- `parse_i64_64x18`: Hófgreining á ASCII-tugakerfishéltölum með `ReadBuf::parse_ascii_int64`
