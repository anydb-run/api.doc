# buf/bench

Kõrge jõudlusega baifpufver ja nullkoopiaskaneerimise võrdluspakett, mis võrdleb [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ja `ReadBuf`) standardraamatukogu `@buffer.Buffer`, `BytesView` ning skalaarsete analüüsirakendustega.

## Käivitamine

Käivitage release-võrdluskatsed Native või Wasm-GC keskkonnas:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Käivitage võrdluskatete skripti, et genereerida võrdlusgraafikud või analüüsida soojuspunkte:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Hinnatavad testid

- `push_u32_le_4k` / `push_u64_le_4k`: partii-kirjutamine väikeendiannos 32-bitiste ja 64-bitiste allkirjastamata täisarvude jaoks
- `push_bytes_64k` / `push_utf8_4k`: suurte baifilõigete lisamine ning ASCII/UTF-8 stringide kodeerimine ja kirjutamine
- `frame_mux_4k`: mitme raami binaarsete pakettide multipleximine kirjutamisel koos pikkuse tagasisisestamisega (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf`-i kiire ühe baifi (`\n`) ja rivi lõpumärgi (`\r\n`) skaneerimine
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` abil ASCII kümnendtäisarvude partii-analüüs
