# http/bench

Sada mikrobenchmarků pro základní komponenty protokolu HTTP, pipeline middleware a pipeline službu HTTP/1.1, měřící dobu analýzy hlaviček požadavků, směrování a zpracování spojení přes paměťové potrubí.

Zahrnuje [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) a [http/h1](https://github.com/anydb-run/api/tree/main/http/h1). Skutečné srovnání přes TCP v lokálním okruhu najdete v [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Spuštění

Spusťte paměťový mikrobenchmark HTTP v prostředí Native nebo Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Jedním příkazem spusťte mikrobenchmarky Native a Wasm-GC i srovnávací test přes TCP v lokálním okruhu:

```bash
bun ./http/bench/script/run.js
```

## Testované položky

- `headers_get_set_64`: operace vyhledávání, nastavování a odstraňování v `Headers` (nerozlišující velikost písmen)
- `cookie_get_multi_64`: `@base.cookie_get` extrahuje zadané pole z požadavkové hlavičky `Cookie` s více klíč-hodnotovými páry
- `router_mw_put_16`: směrování požadavku `PUT` přes `Router` s middleware zásobníkem `Cors`, `RealIp` a `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: zpracování pipeline požadavků `GET` a `PUT` protokolem HTTP/1.1 pomocí `@h1.serve_conn` v paměťovém potrubí
