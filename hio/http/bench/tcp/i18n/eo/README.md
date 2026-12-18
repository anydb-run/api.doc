# http/bench/tcp

Benchmarko por komparo de traktokapablo de HTTP/1.1-loka retira TCP-servilo: sub sama loka retira samtempa ŝarĝtesto, komparu la rendimenton de la memstare evoluigita [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) kun tiu de la oficiala `moonbitlang/core/async/http`-servilo.

La memora mikrobenchmarko troviĝas ĉe [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Maniero ruli

Ĉi tiu benchmarko subtenas nur la celon Native; ĝi povas esti rultata rekte aŭ per resuma skripto por eldoni komparon de traktokapablo:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Taksitaj projektoj

- `tcp_get_c1_300`：unu daŭra konekto sendas sinsekvajn petojn `GET /health`
- `tcp_get_c16_1600`：pluraj samtempaj daŭraj konektoj sendas petojn `GET /health`
- `tcp_put128_c16_1600`：pluraj samtempaj daŭraj konektoj sendas `PUT /echo`-reĝisajn petojn kun ŝarĝo de 128 baitoj
