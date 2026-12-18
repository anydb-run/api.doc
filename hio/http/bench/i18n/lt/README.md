# http/bench

HTTP protokolo pagrindinių komponentų, tarpinės programos konvejerių ir HTTP/1.1 konvejerinės paslaugos mikrobendrobenchmarko rinkinys, matuojantis užklausų antraščių analizės, maršrutizavimo ir atminties konvejerio ryšio apdorojimo trukmę.

Apima [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) ir [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); realaus TCP kilpos palyginimą žr. [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Paleidimo būdas

Atminties lygio HTTP mikrobendrobenchmark paleidimas Native arba Wasm-GC aplinkoje:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Vieno paspaudimu paleidžiami Native ir Wasm-GC mikrobendrobenchmarkai bei TCP kilpos palyginamasis testas:

```bash
bun ./http/bench/script/run.js
```

## Vertinimo projektai

- `headers_get_set_64`：`Headers` didžiųjų ir mažųjų raidžių atžvilgiu nejautri paieška, nustatymas ir šalinimas
- `cookie_get_multi_64`：`@base.cookie_get` ištraukia nurodytą lauką iš `Cookie` užklausos antraštės, turinčios kelias raktų ir reikšmių poras
- `router_mw_put_16`：`Router` atlieka `PUT` maršrutizavimą per `Cors`, `RealIp` ir `TraceLog` tarpinių programų krūvą
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` apdoroja HTTP/1.1 konvejerines `GET` ir `PUT` užklausas atminties konveveryje
