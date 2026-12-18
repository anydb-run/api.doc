# http/bench

HTTP-protokollens grunnkomponentar, mellomvarepipelinar og mikrobensjettsett for HTTP/1.1-pipelining, som mår tidsbruk ved analyse av førespurnadshodar, rutingdistribusjon og handsaming av minnepipelinkoplingar.

Dekkjer [http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) og [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). Samanlikning med ekte TCP-loopback finn du i [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Korleis køyre

Køyre minnebaserte HTTP-mikrobensjett med Native eller Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Køyre Native- og Wasm-GC-mikrobensjett saman med TCP-loopback-samanlikningstest med ein kommando:

```bash
bun ./http/bench/script/run.js
```

## Testpunkt

- `headers_get_set_64`: `Headers`-operasjonar for skiftelagsuavhengig oppslag, oppdatering og sletting
- `cookie_get_multi_64`: `@base.cookie_get` hentar eit spesifikt felt frå ein `Cookie`-førespurnadshode med fleire nøkkel-verdi-par
- `router_mw_put_16`: `Router`-rutingdistribusjon av ein `PUT`-førespurnad gjennom middleware-stakkane `Cors`, `RealIp` og `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` handsamar HTTP/1.1-pipelina `GET`- og `PUT`-førespurnadar over ein minnepipeline
