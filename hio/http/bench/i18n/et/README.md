# http/bench

HTTP-protokolli põhikomponentide, vahetarkvara torustike ja HTTP/1.1 torustikteenuste mikrobenchmarkide komplekt, mis mõõdab pärispealkirjade analüüsimise, marsruudijaotuse ning mälutorustikuühenduste töötlemise kulu.

Hõlmab [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ja [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); reaalset sising-TCP võrdlust vt [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Käivitamine

Käivitage mälutasemel HTTP-mikrobenchmark Native'i või Wasm-GC režiimis:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Käivitage ühe käsklusega Native'i ja Wasm-GC mikrobenchmarkid ning sising-TCP võrdlusrakendus:

```bash
bun ./http/bench/script/run.js
```

## Mikrobotse

- `headers_get_set_64`: `Headers`i suurtähevälistamatu pärispealkirjade otsing, seadistus ja kustutamine
- `cookie_get_multi_64`: `@base.cookie_get` eraldab määratud välja mitme klahvi-väärtusepaariga `Cookie`-pärispealkirjast
- `router_mw_put_16`: `Router`i `PUT`-marsruudijaotus läbi `Cors`, `RealIp` ja `TraceLog` vahetarkvarakihtide
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` töötleb mälutorustikus HTTP/1.1 torustikuga `GET`- ja `PUT`-päringuid
