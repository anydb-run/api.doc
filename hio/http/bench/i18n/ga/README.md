# http/bench

Comhpháirteanna bunúsacha phrótacal HTTP, píblíne meánbhogearraí agus sraith bheagbhreathnuithe ar sheirbhísí píblínithe HTTP/1.1, a thomhaiseann am anailíse ceannteidil iarratas, dáileadh bealaigh agus próiseáil nascanna píblíne cuimhne.

Cumhdaíonn sé [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) agus [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); féach [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) do chomparáid fíor-TCP timpeallaithe.

## Modh rite

Rith beagbhreathnuithe HTTP leibhéal cuimhne faoi Native nó Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Rith na beagbhreathnuithe Native agus Wasm-GC, ina lcóimh leis an tástáil chomparáide TCP timpeallaithe, le haon chlice:

```bash
bun ./http/bench/script/run.js
```

## Gnéithe measúnaithe

- `headers_get_set_64`: Oibríochtaí cuardaigh, socraithe agus scriosta ar `Headers`, neamhspleách ar chás litreacha
- `cookie_get_multi_64`: `@base.cookie_get` ag tarraingt réimse sonraithe as ceannteideal iarratais `Cookie` ilphéire eochairluach
- `router_mw_put_16`: Dáileadh bealaigh `PUT` ag an `Router` trí stac meánbhogearraí `Cors`, `RealIp` agus `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Próiseáil iarratais `GET` agus `PUT` píblínithe HTTP/1.1 ag `@h1.serve_conn` ar phíblíne cuimhne
