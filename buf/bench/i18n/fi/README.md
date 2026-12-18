# buf/bench

Korkean suorituskyvyn bittipuskuri- ja nollakopiointiskannauksen vertailupaketti, jossa [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ja `ReadBuf`) verrataan standardikirjaston `@buffer.Buffer`-, `BytesView`- ja skalaariparsintatoteutuksiin.

## Käyttötapa

Suorita julkaisupainotteiset vertailut Native- tai Wasm-GC-ympäristössä:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Suorita vertailuscrippillä ja tulosta vertailukaavio tai analysoi suoritushuiput:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Arviointikohteet

- `push_u32_le_4k` / `push_u64_le_4k`: joukkokirjoitus little-endian-järjestyksessä olevia 32- ja 64-bittisiä merkitsemättömiä kokonaislukuja
- `push_bytes_64k` / `push_utf8_4k`: suurten bittivipaleiden lisääminen ja ASCII-/UTF-8-merkkijonojen koodaaminen ja kirjoittaminen
- `frame_mux_4k`: usean kehysen binääripakettien multipleksointi kirjoittamisella pituuskenttien jälkitäytöllä (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: `ReadBuf`-toteutuksen nopea yhden merkin (`\n`) ja rivinvaihdon (`\r\n`) skannaus
- `parse_i64_64x18`: `ReadBuf::parse_ascii_int64` -joukkoparsinta ASCII-kymmenlukujärjestelmän kokonaisluvista
