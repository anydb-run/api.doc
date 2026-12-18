# buf/bench

Набор бенчмарков для высокопроизводительных байтовых буферов и сканирования с нулевым копированием, сравнивающий [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` и `ReadBuf`) со стандартными `@buffer.Buffer`, `BytesView` и реализациями скалярного парсинга.

## Как запустить

Запуск release-бенчмарков в среде Native или Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

Запуск через скрипт бенчмарков для вывода сравнительных диаграмм или анализа горячих точек:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## Тестовые сценарии

- `push_u32_le_4k` / `push_u64_le_4k`: пакетная запись беззнаковых целых чисел 32 и 64 бит в порядке младшего байта
- `push_bytes_64k` / `push_utf8_4k`: добавление крупных байтовых срезов и запись закодированных ASCII/UTF-8 строк
- `frame_mux_4k`: мультиплексная запись бинарных пакетов с несколькими кадрами и последующей вставкой длины (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: высокоскоростное сканирование в `ReadBuf` по одиночному байту (`\n`) и последовательности перевода строки (`\r\n`)
- `parse_i64_64x18`: пакетный парсинг ASCII-десятичных целых чисел через `ReadBuf::parse_ascii_int64`
