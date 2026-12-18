# buf/bench

Aukšto našumo baitų buferių ir nulinio kopijavimo nuskaitymo etaloninių testų rinkinys, kuriame [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` ir `ReadBuf`) lyginami su standartinės bibliotekos `@buffer.Buffer`, `BytesView` bei skaliarinių reikšmių analizės implementacijomis.

## Paleidimo būdai

Paleiskite „release" etaloninius testus naudodami „Native" arba „Wasm-GC":

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Paleiskite etaloninių testų scenarijų ir išspausdinkite palyginimo diagramą arba išanalizuokite našumo smailes:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Vertinami testai

- `push_u32_le_4k` / `push_u64_le_4k`: masinis mažojo endijano 32 ir 64 bitų neneigiamų sveikųjų skaičių įrašymas
- `push_bytes_64k` / `push_utf8_4k`: didelio baitų pjūvio pridėjimas ir ASCII/UTF-8 eilučių kodavimo įrašymas
- `frame_mux_4k`: kelių kadrų binarinių paketų daugkartinis įrašymas su ilgio užpildymu (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: spartus vieno baito (`\n`) ir eilutės žymos (`\r\n`) nuskaitymas naudojant `ReadBuf`
- `parse_i64_64x18`: masinis ASCII dešimtainių sveikųjų skaičių analizavimas naudojant `ReadBuf::parse_ascii_int64`
