# buf/bench

Visokozmogljiv komplet za merilne teste skeniranja z bajtnimi predpomnilniki in brezkopirnim prenosom, ki primerjava [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` in `ReadBuf`) s standardno knjižnico `@buffer.Buffer`, `BytesView` ter implementacijami za razčlenjevanje skalarjev.

## Način izvajanja

V okolju Native ali Wasm-GC izvedite merilni test v različici release:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Prek skripta za merilne teste izvedite in izpišite primerjalne grafikone ali analizirajte najzahtevnejše dele:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Merilne postavke

- `push_u32_le_4k` / `push_u64_le_4k`: množično zapisovanje 32-bitnih in 64-bitnih neznakovnih celih števil v little-endian vrstnem redu
- `push_bytes_64k` / `push_utf8_4k`: dodajanje velikih bajtnih rezov ter zapisovanje kodiranih nizov ASCII/UTF-8
- `frame_mux_4k`: večkratno zapisovanje večokvirnih binarnih paketov s popravkom dolžine (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: visokohitrostno skeniranje posameznega bajta (`\n`) in znakov za novo vrstico (`\r\n`) z `ReadBuf`
- `parse_i64_64x18`: množično razčlenjevanje decimalnih celih števil ASCII z `ReadBuf::parse_ascii_int64`
