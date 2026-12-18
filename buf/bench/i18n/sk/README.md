# buf/bench

Vysokovýkonná sada benchmarkov pre bajtové buffere a skenovanie bez kopírovania, ktorá porovnáva [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` a `ReadBuf`) so štandardnou knižnicou `@buffer.Buffer`, `BytesView` a implementáciami skalárneho parsovania.

## Spustenie

Spustite release benchmark v prostredí Native alebo Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Spustite ho prostredníctvom skriptu na benchmarkovanie a zobrazte porovnávací graf alebo analyzujte najnáročnejšie miesta:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Testované položky

- `push_u32_le_4k` / `push_u64_le_4k`: hromadné zapisovanie 32-bitových a 64-bitových bez znamienka celých čísel v poradí little-endian
- `push_bytes_64k` / `push_utf8_4k`: pripájanie veľkých reťazcov bajtov a zapisovanie kódovaných ASCII/UTF-8 reťazcov
- `frame_mux_4k`: hromadné zapisovanie viacerých binárnych rámcov s následným doplnením dĺžky (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: vysokorýchlostné skenovanie jedného bajtu (`\n`) a znakov pre nový riadok (`\r\n`) v `ReadBuf`
- `parse_i64_64x18`: hromadné parsovanie ASCII desatinných celých čísel pomocou `ReadBuf::parse_ascii_int64`
