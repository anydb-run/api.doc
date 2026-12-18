# hix/bench

Набор микробенчмарков и тестов производительности сквозного управления для RPC-фреймворка `hix`, охватывающий кодирование/декодирование линейного протокола, кодирование Cookie и распределение конкурентных запросов на стороне сервера, с сравнением с нативной эталонной реализацией `hix` на Rust.

Основные компоненты: [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) и [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Запуск

Запуск релизных бенчмарков в среде Native или Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

Запуск полного набора бенчмарков для Native, Wasm-GC и контрольной группы на Rust с выводом сводки:

```bash
bun ./hix/bench/script/run.js
```

## Тестируемые показатели

- `frame_encode_16` / `frame_encode_into_16`: независимое кодирование пакетов ответов и кодирование с повторным использованием буфера
- `frame_decode_16` / `frame_decode_view_16`: полное декодирование пакетов ответов и обход представлений без копирования
- `call_li_roundtrip_8`: двусторонний обмен для кодирования/декодирования `icode` пакетных запросов `CallLi` и проверки параметров
- `b64url_roundtrip_64`: пропускная способность кодирования/декодирования base64url для Device Cookie
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: сквозное управление одиночным унарным вызовом, параллельными пакетными вызовами и потоковой передачей на стороне сервера
- `cookie_i_existing`: время полного RPC-цикла с подключённым middleware `CookieI` и валидным Device Cookie
