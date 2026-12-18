# http/bench

Seti ya majaribio madogo ya vipengele vya msingi vya itifaki ya HTTP, mstari wa programu za kati na huduma za pipeline za HTTP/1.1, inayopima muda wa uchanganuzi wa vichwa vya ombi, usambazaji wa njia na uchakataji wa viungo vya pipeline ya kumbukumbu.

Hujumuisha [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) na [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); kulinganisha halisi la TCP ya kurejea nyuma angalia [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Jinsi ya kuendesha

Endesha majaribio madogo ya HTTP ya kiwango cha kumbukumbu chini ya Native au Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Endesha kwa kubofya mara moja majaribio madogo ya Native na Wasm-GC pamoja na jaribio la kulinganisha la TCP ya kurejea nyuma:

```bash
bun ./http/bench/script/run.js
```

## Vipengele vya tathmini

- `headers_get_set_64`: Operesheni za kutafuta, kuweka na kufuta `Headers` ambazo hazizingatii tofauti ya herufi kubwa na ndogo
- `cookie_get_multi_64`: `@base.cookie_get` inayochota uga ulioainishwa kutoka kwenye vichwa vya ombi vya `Cookie` vyenye jozi nyingi ya kichwa na thamani
- `router_mw_put_16`: Usambazaji wa njia ya `PUT` kupitia safu ya programu za kati za `Cors`, `RealIp` na `TraceLog` katika `Router`
- `h1_pipe_get_20` / `h1_pipe_put_10`: Uchakataji wa maombi ya pipeline ya HTTP/1.1 ya `GET` na `PUT` chini ya `@h1.serve_conn` kwenye pipeline ya kumbukumbu
