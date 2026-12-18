# http/bench

Paketa e mikrobenchmark-eve për komponentët bazë të protokollit HTTP, pipeline-t e middleware-ve dhe shërbimet me pipeline HTTP/1.1; mat kohën e analizimit të kryeve të kërkesave, shpërndarjes së rrugëve dhe përpunimit të lidhjeve në pipeline-in e memories.

Përfshin [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) dhe [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); për krahasim real me TCP loopback, shihni [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Mënyra e ekzekutimit

Ekszekutoni mikrobenchmark-et HTTP në nivel memorie në Native ose Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Ekszekutoni me një komandë mikrobenchmark-et Native dhe Wasm-GC si edhe testin krahasues me TCP loopback:

```bash
bun ./http/bench/script/run.js
```

## Projektet e vlerësimit

- `headers_get_set_64`: veprimet e kërkimit, vendosjes dhe fshirjes në `Headers`, pa dalluar shkronjat e mëdha nga të vogla
- `cookie_get_multi_64`: `@base.cookie_get` nxjerr fushën e caktuar nga krye kërkeses `Cookie` me shumë çifte kyç-vlerë
- `router_mw_put_16`: shpërndarja e rrugës `PUT` nga `Router` përmes stivës së middleware-ve `Cors`, `RealIp` dhe `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: përpunimi i kërkesave HTTP/1.1 me pipeline `GET` dhe `PUT` nga `@h1.serve_conn` në pipeline-in e memories
