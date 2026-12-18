# http/bench

HTTP-protocolbasiscomponenten, middleware-pipelines en HTTP/1.1-pipelined-service microbenchmark-suite; meet de verwerkingstijd voor requestheader-parsing, routeringsdistributie en geheugenpipe-verbindingen.

Omvat [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) en [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); voor een echte TCP-loopback-vergelijking zie [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Uitvoeringswijze

Voer geheugenniveau HTTP-microbenchmarks uit onder Native of Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Voer met één commando de Native- en Wasm-GC-microbenchmarks en de TCP-loopback-vergelijkingsuitvoering uit:

```bash
bun ./http/bench/script/run.js
```

## Beoordeelde onderdelen

- `headers_get_set_64`: hoofdletterongevoelige zoek-, instel- en verwijderoperaties op `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extraheert een specifiek veld uit een `Cookie`-requestheader met meerdere sleutel-waardeparen
- `router_mw_put_16`: `PUT`-routeringsdistributie via de `Router` door de `Cors`, `RealIp` en `TraceLog`-middleware-stack
- `h1_pipe_get_20` / `h1_pipe_put_10`: verwerking van HTTP/1.1-pipelined `GET`- en `PUT`-verzoeken via `@h1.serve_conn` op een geheugenpipe
