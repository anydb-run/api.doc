# http/bench/tcp

Benchmark di confronto del throughput del server TCP loopback HTTP/1.1: confronto delle prestazioni del server sviluppato internamente [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) rispetto a quello ufficiale `moonbitlang/core/async/http`, sotto carico concorrente su loopback locale.

Per i microbenchmark a livello di memoria, consultare [http/bench](https://github.com/anydb-run/api/tree/main/http/bench).

## Modalità di esecuzione

Questo benchmark supporta esclusivamente il target Native; può essere eseguito direttamente oppure tramite uno script di aggregazione per il confronto del throughput:

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## Progetti valutati

- `tcp_get_c1_300`: richieste continue `GET /health` su una singola connessione persistente
- `tcp_get_c16_1600`: richieste `GET /health` su più connessioni persistenti concorrenti
- `tcp_put128_c16_1600`: richieste di eco `PUT /echo` con payload di 128 byte su più connessioni persistenti concorrenti
