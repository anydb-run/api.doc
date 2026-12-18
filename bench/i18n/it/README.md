# bench

Libreria ausiliaria per microbenchmark di prestazioni condivisa tra sottopacchetti, che fornisce un timer a mediana adattivo, un costruttore di dati di test deterministici e uno strumento di formattazione delle metriche JSON, con supporto per i target Native, Wasm, Wasm-GC e JS.

## Esempio d'uso

Introdurre in `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Utilizzare il timer a mediana adattivo per misurare i tempi di esecuzione del kernel sincrono e asincrono e produrre metriche strutturate unificate:

```moonbit
// Preparare una slice di input deterministico ed eseguire la temporizzazione del microbenchmark adattivo
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Esportare le metriche JSON nel formato di throughput in byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Descrizione delle interfacce

### Temporizzazione a mediana adattiva

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: calibra il numero di iterazioni tramite un singolo pre-riscaldamento o un budget temporale e restituisce `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: misura il tempo mediano in microsecondi per ogni ciclo di un carico di lavoro asincrono

### Dati deterministici e metriche JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: genera sequenze di byte pseudo-casuali riproducibili tra diversi benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: costruisce oggetti JSON standard per i risultati dei benchmark

Per il codice sorgente e i test, consultare [bench](https://atomgit.com/anydb/api/tree/main/bench).
