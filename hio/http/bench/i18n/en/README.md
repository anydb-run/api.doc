# http/bench

Micro-benchmark suite for core HTTP protocol components, middleware pipelines, and HTTP/1.1 pipelined serving, measuring the latency of request-header parsing, route dispatch, and in-memory pipe connection handling.

Covers [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) and [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); see [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) for real loopback TCP comparisons.

## How to Run

Run in-memory HTTP micro-benchmarks under Native or Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Run Native, Wasm-GC micro-benchmarks, and loopback TCP comparison tests in one command:

```bash
bun ./http/bench/script/run.js
```

## Benchmarks

- `headers_get_set_64`: case-insensitive lookup, set, and delete operations on `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extracting a specific field from a multi-pair `Cookie` request header
- `router_mw_put_16`: `PUT` route dispatch on `Router` through the `Cors`, `RealIp`, and `TraceLog` middleware stack
- `h1_pipe_get_20` / `h1_pipe_put_10`: pipelined HTTP/1.1 `GET` and `PUT` request handling via `@h1.serve_conn` over in-memory pipes
