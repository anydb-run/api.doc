# http/bench

Suite di microbenchmark per i componenti di base del protocollo HTTP, le pipeline di middleware e i servizi di pipeline HTTP/1.1, che misura i tempi di elaborazione del parsing degli header di richiesta, della distribuzione del routing e del trattamento delle connessioni tramite pipe in memoria.

Comprende [http/base](https://github.com/anydb-run/api/tree/main/http/base), [http/srv](https://github.com/anydb-run/api/tree/main/http/srv), [http/mw](https://github.com/anydb-run/api/tree/main/http/mw) e [http/h1](https://github.com/anydb-run/api/tree/main/http/h1); per il confronto reale tramite TCP loopback, consultare [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp).

## Modalità di esecuzione

Esecuzione dei microbenchmark HTTP a livello di memoria in ambiente Native o Wasm-GC:

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Esecuzione in un solo comando dei microbenchmark Native e Wasm-GC e del test di confronto TCP loopback:

```bash
bun ./http/bench/script/run.js
```

## Progetti sottoposti a benchmark

- `headers_get_set_64`: operazioni di ricerca, impostazione e rimozione case-insensitive su `Headers`
- `cookie_get_multi_64`: estrazione di un campo specifico da un header di richiesta `Cookie` con più coppie chiave-valore tramite `@base.cookie_get`
- `router_mw_put_16`: distribuzione del routing `PUT` tramite `Router` attraversando la stack di middleware `Cors`, `RealIp` e `TraceLog`
- `h1_pipe_get_20` / `h1_pipe_put_10`: elaborazione di richieste HTTP/1.1 pipelined `GET` e `PUT` su pipe in memoria tramite `@h1.serve_conn`
