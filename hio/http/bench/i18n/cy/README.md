# http/bench

Dillad HTTP sylfaenol, piblinellau cyfrwng a chynllun mesuriadau micro gwasanaeth HTTP/1.1 pibiedig, yn mesur amser parodi rhagosodiadau, rhannu llwybr a gweithgaredd cysylltiad pibell mewn mynegion.

Mae'n cwmpasu [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) a [http/h1](https://github.com/anydb-run/api/tree/main/http/h1), gweler [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ar gyfer cymhariaeth TCP loopback go iawn.

## Sut i weithredu

Gweithredu mesuriadau micro HTTP ar lefel mynegion o dan Native neu Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Gweithredu mewn un clic: mesuriadau micro Native, Wasm-GC a phrofiadau cymhariaeth loopback TCP:

```bash
bun ./http/bench/script/run.js
```

## Eitemau asesu

- `headers_get_set_64`: gweithrediadau parodi, osod a dileu `Headers` heb sensitifedd capswl
- `cookie_get_multi_64`: `@base.cookie_get` yn tynnu ffield penodol o bennyn `Cookie` lluosog pâr allwedd-gwerth
- `router_mw_put_16`: rhannu llwybr `PUT` trwy `Router` dros biblinell gyfrwng o `Cors`, `RealIp` a `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: gweithgaredd cae HTTP/1.1 pibiedig `GET` a `PUT` trwy `@h1.serve_conn` ar bibell mewn mynegion
