# buf/bench

Visokoučinkovit set za benchmarking bajterskih međuspojnih memorija i skeniranja bez kopiranja, koji uspoređuje [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` i `ReadBuf`) s implementacijama standardne biblioteke `@buffer.Buffer`, `BytesView` te dekodingom skalarne vrijednosti.

## Način pokretanja

Pokretanje release benchmarka u Native ili Wasm-GC okruženju:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Pokretanje kroz benchmark skriptu uz izlaz usporednih grafikona ili profiliranje toplotnih točaka:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Mjereni elementi

- `push_u32_le_4k` / `push_u64_le_4k`: masovno upisivanje 32-bitnih i 64-bitnih bezpredznakovnih cijelih brojeva u little-endian formatu
- `push_bytes_64k` / `push_utf8_4k`: dodavanje velikih presjeka bajtova te upis kodiranih ASCII/UTF-8 nizova
- `frame_mux_4k`: višestruki upis binarnih paketa s više okvira uz naknadno popunjavanje duljine (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: brzo skeniranje `ReadBuf`-a za pojedinačni bajt (`\n`) i znak novog retka (`\r\n`)
- `parse_i64_64x18`: masovno dekodiranje ASCII desetkovnih cijelih brojeva putem `ReadBuf::parse_ascii_int64`
