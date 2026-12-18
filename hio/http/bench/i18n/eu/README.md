# http/bench

HTTP protokoloaren osagai oinarriak, bitartekarien katea eta HTTP/1.1 kateatutako zerbitzuen mikro-neurgailu-sorta; eskaera-buruen analisian, bideratze-banaketaetan eta memoria-pipeetako konexioen prozesamenduan gastatutako denbora neurtzen du.

[http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) eta [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) osagaiak hartzen ditu barne; benetako loopback TCP konparazioa [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) ikus daiteke.

## Exekuzio-modua

Exekutatu memoriako mailako HTTP mikro-neurgailua Native edo Wasm-GC moduan:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Exekutatu Native eta Wasm-GC mikro-neurgailuak, baita loopback TCP konparazio-proba ere, komando bakarrean:

```bash
bun ./http/bench/script/run.js
```

## Ebaluazio-probak

- `headers_get_set_64`: `Headers` egituraren letra-handi/txikiarekiko sentikortasunik gabeko bilaketa, ezarpen eta ezabatze-eragiketak
- `cookie_get_multi_64`: `@base.cookie_get` erabiliz, `Cookie` eskaera-buruaren balio anitzeko pareetatik zehaztutako atala ateratzea
- `router_mw_put_16`: `Router` egiturak `Cors`, `RealIp` eta `TraceLog` bitartekari-stackaren bidez egiten duen `PUT` bideratze-banaketa
- `h1_pipe_get_20` / `h1_pipe_put_10`: `@h1.serve_conn` erabiliz, memoria-pipe batean HTTP/1.1en kateatutako `GET` eta `PUT` eskaerak prozesatzea
