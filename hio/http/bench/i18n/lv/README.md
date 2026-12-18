# http/bench

HTTP protokola pamata komponentu, starpniecības cauruļvadu un HTTP/1.1 cauruļvadu pakalpojumu mikrotestu komplekts, kas mēra pieprasījumu galviņu parsēšanas, maršrutēšanas un atmiņas cauruļvadu savienojumu apstrādes laiku.

Ietver [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) un [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); reāla loopback TCP salīdzinājums skatāms [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Palaišanas veids

Palaist atmiņas līmeņa HTTP mikrotestus Native vai Wasm-GC vidē:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Ar vienu komandu palaist Native un Wasm-GC mikrotestus, kā arī loopback TCP salīdzinājuma testu:

```bash
bun ./http/bench/script/run.js
```

## Benchmarķi

- `headers_get_set_64`: `Headers` reģistra neatkarīgas meklēšanas, iestatīšanas un dzēšanas darbības
- `cookie_get_multi_64`: `@base.cookie_get` norādītā lauka izguve no `Cookie` pieprasījuma galviņas ar vairākiem atslēgvērtu pāriem
- `router_mw_put_16`: `Router` veiktā `PUT` maršrutēšana, izmantojot `Cors`, `RealIp` un `TraceLog` starpnieka kārtu
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` veiktā HTTP/1.1 cauruļvadu `GET` un `PUT` pieprasījumu apstrāde atmiņas cauruļvadā
