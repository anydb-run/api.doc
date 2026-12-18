# http/bench

Базови компоненти на протокола HTTP, конвейер от междинен софтуер и микробенчмарков пакет за конвейерни услуги по HTTP/1.1, измерващ времето за анализ на заглавки, маршрутизиране и обработка на връзки през паметови конвейери.

Обхваща [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) и [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); сравнение с реален TCP в затворен контур вижте в [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Начин на изпълнение

Изпълнете микробенчмарк на HTTP на ниво памет в Native или Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Единична команда за изпълнение на микробенчмарковете в Native и Wasm-GC, както и на сравнителния тест с TCP в затворен контур:

```bash
bun ./http/bench/script/run.js
```

## Тествани показатели

- `headers_get_set_64`: операции за търсене, задаване и изтриване в `Headers` при безразличие към регистъра
- `cookie_get_multi_64`: `@base.cookie_get` извлича зададено поле от заглавка `Cookie` с множество двойки ключ–стойност
- `router_mw_put_16`: маршрутизиране на `PUT` през стека от междинен софтуер `Cors`, `RealIp` и `TraceLog` в `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: обработка на конвейерни `GET` и `PUT` заявки по HTTP/1.1 чрез `@h1.serve_conn` в паметови конвейери
