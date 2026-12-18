# http/bench

Kit beag-thomhais airson pàirtean bunaiteach phròtacal HTTP, pìoban eadar-mheadhanach agus seirbheisean pìobachaidh HTTP/1.1, a' tomhas ùine phròiseasaidh airson mìneachadh ceann-lìn iarrtasan, sgaoileadh ruathair agus ceanglaichean pìoba cuimhne.

A' còmhdach [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) agus [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); faic [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) airson coimeas TCP cearcall-fìor.

## Dòigh ruith

Ruitheadh beag-thomhais HTTP aig ìre na cuimhne fo Native no Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Ruitheadh aon-bhriogaidh airson beag-thomhais Native agus Wasm-GC, còmhla ri deuchainn choimeas TCP cearcall:

```bash
bun ./http/bench/script/run.js
```

## Pròiseactan measaidh

- `headers_get_set_64`: obrachaidhean lorgaidh, suidheachaidh agus sguoireadh neo-chùis-litrichean airson `Headers`
- `cookie_get_multi_64`: `@base.cookie_get` a' tarraing raon sònraichte à ceann-lìn `Cookie` ioma-phàir-uchd
- `router_mw_put_16`: sgaoileadh ruathair `PUT` tro stac eadar-mheadhanach `Cors`, `RealIp` agus `TraceLog` ann an `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: pròiseasadh iarrtasan pìobachaidh HTTP/1.1 `GET` agus `PUT` aig `@h1.serve_conn` thairis air pìoba cuimhne
