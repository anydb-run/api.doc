# http/bench

Conxuntos de microbenchmarking para os compoñentes básicos do protocolo HTTP, o encadeamento de middleware e o servizo de pipeline HTTP/1.1, que miden o tempo de análise dos cabeceiros de solicitude, a distribución do enrutamento e o procesamento de conexións mediante canles de memoria.

Inclúe [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) e [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); para unha comparación real mediante TCP de bucle, véxase [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Modo de execución

Executar microbenchmarking HTTP a nivel de memoria en Native ou Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Executar cun só comando os microbenchmarking en Native e Wasm-GC, así como a proba comparativa mediante TCP de bucle:

```bash
bun ./http/bench/script/run.js
```

## Probas realizadas

- `headers_get_set_64`: operacións de consulta, establecemento e eliminación en `Headers`, independentemente de maiúsculas e minúsculas
- `cookie_get_multi_64`: `@base.cookie_get` extrae un campo especificado dun cabeceiro de solicitude `Cookie` con múltiples pares clave-valor
- `router_mw_put_16`: distribución de rutas `PUT` no `Router` a través da cadea de middleware formada por `Cors`, `RealIp` e `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: procesamento de solicitudes HTTP/1.1 en modo pipeline mediante `@h1.serve_conn` nunha canle de memoria, tanto para `GET` como para `PUT`
