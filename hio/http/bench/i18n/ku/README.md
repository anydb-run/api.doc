# http/bench

Kîta mîkro-pîvanan a pêkhateyên bingehîn ên protokola HTTP, lîneya navîn û xizmeta lîneyîkerî ya HTTP/1.1; dema xwendina serşokên daxwazê, belavkirina rêçê û pêvajoya girêdanên boriyên bîranînê dipîve.

Ev [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) û [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) dihewîne; ji bo berawirdkirina rastîn a TCP-ya vegerandinê, binêre [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Awayê xebitandinê

Di bin Native an Wasm-GC de mîkro-pîvanên HTTP yên asta bîranînê bixebitîne:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Bi yek klîkê mîkro-pîvanên Native û Wasm-GC herwiha testa berawirdkirinê ya TCP-ya vegerandinê bixebitîne:

```bash
bun ./http/bench/script/run.js
```

## Projeyên pîvanê

- `headers_get_set_64`: Operasyonên lêgerîn, danîn û jêbirinê yên `Headers` ku ji mezinahiya tîpan ve bêbandor in
- `cookie_get_multi_64`: `@base.cookie_get` ji serşoka daxwazê ya `Cookie` ya bi gelek cotên mîheng-û-nirxan qada diyarkirî derdixe
- `router_mw_put_16`: Belavkirina rêça `PUT` ji `Router` ve piştî derbasîbûna staka navînên `Cors`, `RealIp` û `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Pêvajoya daxwazên HTTP/1.1 yên lîneyîkerî yên `GET` û `PUT` li ser boriya bîranînê bi `@h1.serve_conn`
