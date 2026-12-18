# buf/bench

Висок перформансен бајтерски бафер и комплет за реперни тестирања на скенирање без копирање, кој ги споредува [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` и `ReadBuf`) со стандардните `@buffer.Buffer`, `BytesView` и имплементациите за скаларно парсирање.

## Начин на извршување

Извршете реперно тестирање во release режим под Native или Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Извршете го преку реперната скрипта и испечатете ги споредбените дијаграми или анализирајте ги жешките точки:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Предмети на евалуација

- `push_u32_le_4k` / `push_u64_le_4k`: групно запишување малоендијански 32-битни и 64-битни беззнакни цели броеви
- `push_bytes_64k` / `push_utf8_4k`: додавање на големи бајтерски сечки и запишување со кодирање на ASCII/UTF-8 стрингови
- `frame_mux_4k`: мултиплексно запишување на повеќе бинарни рамки со пополнување на должината (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: брзо скенирање со `ReadBuf` на еден бајт (`\n`) и на прекин на ред (`\r\n`)
- `parse_i64_64x18`: групно парсирање на ASCII-децимални цели броеви преку `ReadBuf::parse_ascii_int64`
