# http/bench

HTTP протоколунун негизги компоненттери, middleware конвейери жана HTTP/1.1 конвейерлештирилген кызмат үчүн микро-өлчөө топтомун; сурам баштыгын талдоо, жол бөлүштүрүү жана эстутумдук конвейер байланышын иштетүү убактысын өлчөйт.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) жана [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) бөлүктөрүн камтыйт; чыныгы loopback TCP салыштыруусу [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) бөлүгүндө каралат.

## Иштетүү ыкмасы

Native же Wasm-GC чөйрөсүндө эстутумдук деңгээлдеги HTTP микро-өлчөөлөрүн иштетүү:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native, Wasm-GC микро-өлчөөлөрүн жана loopback TCP салыштырмалуу тесттерин бир баскыч менен иштетүү:

```bash
bun ./http/bench/script/run.js
```

## Өлчөөлөр

- `headers_get_set_64`: `Headers` үчүн регистрге карабастан издөө, коюу жана жок кылуу операциялары
- `cookie_get_multi_64`: `@base.cookie_get` аркылуу көп ачкыч-маанилүү `Cookie` сурам баштыгынан белгиленген талааны алуу
- `router_mw_put_16`: `Cors`, `RealIp` жана `TraceLog` middleware тизмеси аркылуу `Router` жолунан `PUT` бөлүштүрүү
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` аркылуу эстутумдук конвейерде HTTP/1.1 конвейерлештирилген `GET` жана `PUT` сурамдарын иштетүү
