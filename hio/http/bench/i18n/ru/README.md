# http/bench

Микробенчмарк базовых компонентов протокола HTTP, конвейера промежуточного ПО и конвейерного сервиса HTTP/1.1, измеряющий время разбора заголовков запросов, маршрутизации и обработки соединений через pipe в памяти.

Включает [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) и [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). Сравнение через реальный loopback TCP см. в [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Способ запуска

Запуск HTTP-микробенчмарка на уровне памяти в среде Native или Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Одним запуском: микробенчмарки Native и Wasm-GC плюс контрольный тест loopback TCP:

```bash
bun ./http/bench/script/run.js
```

## Замеряемые показатели

- `headers_get_set_64`: операции поиска, установки и удаления в `Headers` без учёта регистра
- `cookie_get_multi_64`: `@base.cookie_get` — извлечение указанного поля из заголовка `Cookie` с несколькими парами «ключ-значение»
- `router_mw_put_16`: маршрутизация `PUT`-запроса через `Router` со стеком промежуточного ПО `Cors`, `RealIp` и `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: обработка конвейерных HTTP/1.1 `GET` и `PUT` запросов через `@h1.serve_conn` на pipe в памяти
