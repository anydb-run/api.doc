# http/bench

Kit de microbenchmarking per als components bàsics del protocol HTTP, les canonades de middleware i el servei de pipeline HTTP/1.1, que mesura el temps d'execució del processament dels encapçalaments de sol·licitud, la distribució d'encaminament i les connexions de pipeline de memòria.

Abasta [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) i [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); per a una comparativa real amb TCP de bucle intern, vegeu [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Com executar-lo

Executeu el microbenchmark HTTP a nivell de memòria en entorn Native o Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Executeu amb un sol comandament els microbenchmarks Native i Wasm-GC, així com la prova comparativa amb TCP de bucle intern:

```bash
bun ./http/bench/script/run.js
```

## Proves evaluades

- `headers_get_set_64`: operacions de consulta, establiment i supressió insensibles a majúscules i minúscules en `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extreu un camp especificat d'un encapçalament `Cookie` amb múltiples clau-valor
- `router_mw_put_16`: distribució d'encaminament d'una sol·licitud `PUT` pel `Router` després de passar per la pila de middleware `Cors`, `RealIp` i `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: processament de sol·licituds HTTP/1.1 de pipeline `GET` i `PUT` mitjançant `@h1.serve_conn` en un pipeline de memòria
