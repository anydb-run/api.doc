# http/bench

HTTP protocol basic components, middleware pipeline, at HTTP/1.1 pipelining service microbenchmark suite para sukatin ang oras ng pag-parse ng request header, routing distribution, at pagproseso ng memory pipe connection.

Kasama ang [http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) at [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); para sa totoong loopback TCP comparison, tingnan ang [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Paraan ng pagpapatakbo

Patakbuhin ang memory-level HTTP microbenchmark sa ilalim ng Native o Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Isang-click na pagpapatakbo ng Native, Wasm-GC microbenchmark, at loopback TCP comparison test:

```bash
bun ./http/bench/script/run.js
```

## Mga sinusuring item

- `headers_get_set_64`: case-insensitive na pag-query, pag-set, at pag-delete sa `Headers`
- `cookie_get_multi_64`: kinukuha ng `@base.cookie_get` ang tinukoy na field mula sa multi-key-value `Cookie` request header
- `router_mw_put_16`: `PUT` routing distribution ng `Router` sa pamamagitan ng `Cors`, `RealIp`, at `TraceLog` middleware stack
- `h1_pipe_get_20` / `h1_pipe_put_10`: pagproseso ng HTTP/1.1 pipelined `GET` at `PUT` requests sa memory pipe gamit ang `@h1.serve_conn`
