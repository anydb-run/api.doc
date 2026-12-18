# buf/bench

Реперни скуп за високоперформансне бајт-бафере и скенирање без копирања, који пореди [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` и `ReadBuf`) са стандардном библиотеком `@buffer.Buffer`, `BytesView` и имплементацијама за парсирање скаларних вредности.

## Најн покретања

Покрените release реперни тест у Native или Wasm-GC окружењу:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Покрените преко реперне скрипте и изведите упоредне графиконе или анализу најзахтевнијих делова:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Предмети мерења

- `push_u32_le_4k` / `push_u64_le_4k`: групно уписивање 32-битних и 64-битних беззнакових целих бројева у малоендијанском редоследу
- `push_bytes_64k` / `push_utf8_4k`: додавање великих бајтских сегмената и кодирано уписивање ASCII/UTF-8 низова
- `frame_mux_4k`: вишеоквирно уписивање бинарних пакета са накнадним попуњавањем дужине (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: брзо скенирање једног бајта (`\n`) и ознаке новог реда (`\r\n`) у `ReadBuf`
- `parse_i64_64x18`: групно парсирање ASCII децималних целих бројева помоћу `ReadBuf::parse_ascii_int64`
