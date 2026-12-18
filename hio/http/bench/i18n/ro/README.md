# http/bench

Componente de bază ale protocolului HTTP, pipeline-uri de middleware și un set de micro-benchmark-uri pentru servicii pipeline HTTP/1.1, care măsoară timpul de parsare a antetelor de cerere, distribuirea rutelor și gestionarea conexiunilor pe pipeline-uri de memorie.

Acoperă [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) și [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); pentru comparația reală prin TCP loopback, consultați [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Mod de rulare

Rulați micro-benchmark-urile HTTP la nivel de memorie în Native sau Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Rulați cu o singură comandă micro-benchmark-urile Native și Wasm-GC, precum și testul comparativ prin TCP loopback:

```bash
bun ./http/bench/script/run.js
```

## Proiecte evaluate

- `headers_get_set_64`: operațiuni de interogare, setare și ștergere insensibile la majuscule/minuscule pe `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` extrage câmpul specificat din antetul de cerere `Cookie` cu mai multe perechi cheie-valoare
- `router_mw_put_16`: distribuirea rutelor `PUT` prin stiva de middleware `Cors`, `RealIp` și `TraceLog` în `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: procesarea cererilor pipeline HTTP/1.1 `GET` și `PUT` pe un pipeline de memorie prin `@h1.serve_conn`
