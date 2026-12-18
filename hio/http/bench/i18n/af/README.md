# http/bench

Basiskomponente van die HTTP-protokol, middleware-pyplyne en ’n HTTP/1.1-pyplyniedienste-mikrotoetsstel wat die verwerkingstyd vir kop-ontleding, roeteverspreiding en geheuepyplynverbindinge meet.

Omvat [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) en [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); vir ’n werklike TCP-lus-terug-vergelyking sien [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Bedieningsmetode

Voer die geheuevlak-HTTP-mikrotoets onder Native of Wasm-GC uit:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Voer met een klik die Native- en Wasm-GC-mikrotoets sowel as die TCP-lus-terug-vergelykingstoets uit:

```bash
bun ./http/bench/script/run.js
```

## Toetsitems

- `headers_get_set_64`: `Headers`-navrae, -instellings en -verwysings wat nie hoofslettergevoelig is nie
- `cookie_get_multi_64`: `@base.cookie_get` onttrek die gespesifiseerde veld uit ’n `Cookie`-versoekkop met veelvoudige sleutel-waardepare
- `router_mw_put_16`: `Router` se `PUT`-roeteverspreiding deur die `Cors`, `RealIp` en `TraceLog`-middlewarestapel
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` se verwerking van HTTP/1.1-pyplyniede `GET`- en `PUT`-versoeke oor ’n geheuepyplyn
