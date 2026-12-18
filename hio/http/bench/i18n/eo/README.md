# http/bench

Mikrobenchmarka kolektivo pri bazaj komponantoj de la HTTP-protokolo, pipo de mezmoluloj kaj HTTP/1.1-pipigitaj servoj, mezuranta la konsumitan tempon de analizado de petokapoj, distribuado de vojoj kaj prilaborado de konektoj tra memori-pipo.

Kovras [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) kaj [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); komparo kun vera ringloka TCP troviĝas ĉe [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Maniero ruli

Ekzektu la memori-nivelan HTTP-mikrobenchmarkon sub Native aŭ Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Ekzektu per unu komando la mikrobenchmarkojn sub Native kaj Wasm-GC, kune kun la kompara testo de TCP-ringloko:

```bash
bun ./http/bench/script/run.js
```

## Taksitaj objektoj

- `headers_get_set_64`: interrogo, instalo kaj forigo de `Headers`, ne distingante suprajn de malaltajn literojn
- `cookie_get_multi_64`: `@base.cookie_get` elprenas specifan kampon el `Cookie`-petokapo enhanta plurajn ŝlosel-valorajn parojn
- `router_mw_put_16`: `PUT`-voj-distribuado de `Router` tra la mezmolula stako `Cors`, `RealIp` kaj `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: prilaborado de HTTP/1.1-pipigitaj `GET`- kaj `PUT`-petoj fare de `@h1.serve_conn` sur memori-pipo
