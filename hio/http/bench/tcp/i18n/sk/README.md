# http/bench/tcp

HTTP/1.1 Benchmark porovnávajúci priepustnosť loopback TCP servera – pri rovnakom lokálnom konkurenčnom zaťažení porovnáva výkon vlastného [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) a oficiálneho servera `moonbitlang/core/async/http`.

Memoriový mikrobenchmark nájdete v [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Spustenie

Tento benchmark podporuje iba cieľ Native; možno ho spustiť priamo alebo prostredníctvom súhrnného skriptu pre porovnanie priepustnosti:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testované položky

- `tcp_get_c1_300`: Jedno trvalé spojenie s po sebe nasledujúcimi požiadavkami `GET /health`
- `tcp_get_c16_1600`: Viaceré konkurenčné trvalé spojenia s požiadavkami `GET /health`
- `tcp_put128_c16_1600`: Viaceré konkurenčné trvalé spojenia odosielajúce echo požiadavky `PUT /echo` s 128-bajtovou náložou
