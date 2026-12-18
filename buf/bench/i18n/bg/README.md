# buf/bench

Комплект от бенчмаркове за високоефективни байтови буфери и сканиране без копиране, сравняващ [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` и `ReadBuf`) със стандартната библиотека `@buffer.Buffer`, `BytesView` и реализации за скаларно разчитане.

## Начин на изпълнение

Изпълнете release бенчмарка в среда Native или Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Изпълнете чрез скрипта за бенчмаркове и генерирайте сравнителна диаграма или анализирайте най-натоварените участъци:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Тествани операции

- `push_u32_le_4k` / `push_u64_le_4k`: масово записване на 32- и 64-битови беззнакови цели числа в малък ендиан
- `push_bytes_64k` / `push_utf8_4k`: добавяне на голям байтов срез и записване чрез кодиране на ASCII/UTF-8 стрингове
- `frame_mux_4k`: записване на мултиплексирани бинарни пакети с множество кадри и последващо запълване на дължината (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: бързо сканиране с `ReadBuf` за единичен байт (`\n`) и редови прекъсвач (`\r\n`)
- `parse_i64_64x18`: масово разчитане на ASCII десетични цели числа чрез `ReadBuf::parse_ascii_int64`
