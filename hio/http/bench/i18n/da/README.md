# http/bench

Grundlæggende komponenter i HTTP-protokollen, middleware-pipelines og mikrobenchmark-suites til pipelining-tjenester i HTTP/1.1, som måler tiden det tager at analysere forespørgselsoverskrifter, distribuere routing og behandle forbindelser via hukommelsespipelines.

Omfatter [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) og [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). En sammenligning med real TCP-loopback findes i [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Sådan køres det

Kør mikrobenchmark på hukommelsesniveau for HTTP under Native eller Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Kør mikrobenchmark for Native og Wasm-GC samt en sammenlignende test med TCP-loopback med ét klik:

```bash
bun ./http/bench/script/run.js
```

## Evalueringsprojekter

- `headers_get_set_64`: Følsomme og ikke-følsomme forespørgsler, indstillinger og sletninger af `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` udtrækker angivne felter fra en `Cookie`-forespørgselsoverskrift med flere nøgle-værdi-par
- `router_mw_put_16`: `Router`-routingdistribution af `PUT`-forespørgsler gennem middleware-stakken `Cors`, `RealIp` og `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Behandling af HTTP/1.1-pipelinede `GET`- og `PUT`-forespørgsler via `@h1.serve_conn` på en hukommelsespipeline
