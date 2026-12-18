# http/bench

Základné komponenty protokolu HTTP, pipeline middleware a mikrobenchmarkový balík pre pipeline služby HTTP/1.1, merajúci čas analýzy hlavičiek požiadaviek, smerovania a spracovania pripojení cez pamäťové potrubia.

Zahŕňa [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) a [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); porovnanie s reálnym TCP loopbackom nájdete v [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Spôsob spustenia

Spustenie mikrobenchmarku HTTP na úrovni pamäte v režime Native alebo Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Jedným príkazom spustenie mikrobenchmarkov pre Native a Wasm-GC aj porovnávací test s TCP loopbackom:

```bash
bun ./http/bench/script/run.js
```

## Hodnotené položky

- `headers_get_set_64`： operácie vyhľadávania, nastavovania a odstraňovania v `Headers` nezávislé od veľkosti písmen
- `cookie_get_multi_64`： `@base.cookie_get` extrahuje zadané polia z požiadavkovej hlavičky `Cookie` obsahujúcej viacero kľúč-hodnotových párov
- `router_mw_put_16`： smerovanie požiadavky `PUT` cez zásobník middleware `Cors`, `RealIp` a `TraceLog` v `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`： spracovanie pipelineovaných požiadaviek `GET` a `PUT` pomocou `@h1.serve_conn` v pamäťovom potrubí
