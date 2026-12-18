# http/bench

Микробенчмарк-сета за основни HTTP компоненти, цевковод на посреднички и конвейерни HTTP/1.1 услуги; мери време за парсирање на заглавја на барања, распределба на рутирање и обработка на мемориски pipe врски.

Опфаќа [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) и [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); споредба со реален loopback TCP е достапна во [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Начин на извршување

Извршете микробенчмарк на HTTP на мемориско ниво под Native или Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Со една команда извршете ги Native и Wasm-GC микробенчмарковите и loopback TCP споредбениот тест:

```bash
bun ./http/bench/script/run.js
```

## Предмети за мерење

- `headers_get_set_64`: операции за пребарување, поставување и бришење на `Headers` без разлика на големи/мали букви
- `cookie_get_multi_64`: `@base.cookie_get` извлекување на наведено поле од `Cookie` заглавје со повеќе клуч-вредности
- `router_mw_put_16`: распределба на `PUT` рутирање преку стек од посреднички `Cors`, `RealIp` и `TraceLog` во `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: обработка на конвейерни HTTP/1.1 `GET` и `PUT` барања преку `@h1.serve_conn` на мемориска pipe
