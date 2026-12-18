# http/bench

Mikrobenchmarkssvit för HTTP-protokollets baskomponenter, middleware-pipelines och HTTP/1.1-pipeliningtjänst, mäter latens för tolkning av begärningshuvuden, rutt-distribution och hantering av anslutningar via minnespipelinor.

Inkluderar [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) och [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). För jämförelse med verklig TCP-loopback, se [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Körning

Kör HTTP-mikrobenchmark på minnesnivå i Native eller Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Kör Native- och Wasm-GC-mikrobenchmark samt loopback TCP-jämförelsetest med ett kommando:

```bash
bun ./http/bench/script/run.js
```

## Utvärderingsmoment

- `headers_get_set_64`: Skiftlägesoberoende sökning, inställning och radering av `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extraherar ett specificerat fält från en `Cookie`-begärningshuvud med flera nyckel-värde-par
- `router_mw_put_16`: `Router` distribuerar en `PUT`-förfrågan genom middleware-stacken `Cors`, `RealIp` och `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` hanterar pipelineda HTTP/1.1-`GET`- och `PUT`-förfrågningar över en minnespipeline
