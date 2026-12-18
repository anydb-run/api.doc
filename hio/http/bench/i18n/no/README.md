# http/bench

Mikrobenchmarksett for grunnleggende HTTP-protokollkomponenter, middleware-pipelines og HTTP/1.1-pipeliningtjenester, som måler tidsforbruk ved analyse av forespørselshoder, rutefordeling og håndtering av minnepipelinekoblinger.

Omfatter [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) og [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). Sammenligning med ekte TCP-loopback finnes i [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Slik kjører du det

Kjør HTTP-mikrobenchmarken på minnenivå med Native eller Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Kjør alle mikrobenchmarkene for Native og Wasm-GC samt TCP-loopback-sammenligningstesten med én kommando:

```bash
bun ./http/bench/script/run.js
```

## Evalueringspunkter

- `headers_get_set_64`: Skiftestatusufølsom søk, innstilling og sletting av `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` uttrekker et bestemt felt fra `Cookie`-forespørselshode med flere nøkkel-verdi-par
- `router_mw_put_16`: `PUT`-rutefordeling for `Router` gjennom middleware-stakken med `Cors`, `RealIp` og `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` håndterer pipelinede HTTP/1.1-`GET`- og `PUT`-forespørsler i en minnepipeline
