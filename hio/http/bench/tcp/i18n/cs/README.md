# http/bench/tcp

HTTP/1.1 Benchmark srovnávající propustnost TCP serveru na lokálním loopbacku: při souběžném zatěžování na stejném stroji se porovnává výkon vlastního [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) s oficiálním `moonbitlang/core/async/http` serverem.

Memoriový mikrobenchmark najdete v [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Spuštění

Tento benchmark podporuje pouze cíl Native; lze jej spustit přímo nebo pomocí souhrnného skriptu zobrazit srovnání propustnosti:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Testované položky

- `tcp_get_c1_300`: nepřetržité požadavky `GET /health` přes jedno trvalé spojení
- `tcp_get_c16_1600`: požadavky `GET /health` přes více souběžných trvalých spojení
- `tcp_put128_c16_1600`: echo požadavky `PUT /echo` s 128bajtovou užitečnou datovou částí přes více souběžných trvalých spojení
