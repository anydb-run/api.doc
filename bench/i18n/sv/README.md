# bench

Ett hjälplibrarium för prestandamikrobenchmarks som delas mellan subpaket, med adaptiva median-timers, deterministiska testdatabyggare och verktyg för formatering av JSON-mått, med stöd för målen Native, Wasm, Wasm-GC och JS.

## Exempel på användning

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Mät den synkrona och asynkrona kärntiden med en adaptiv median-timer och skriv ut enhetliga strukturerade mått:

```moonbit
// Förbered deterministiska indatasekvenser och kör adaptiv mikrobenchmark-timering
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Skriv ut JSON-mått i bytegenomströmningsformat
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Gränssnittsbeskrivning

### Adaptiv median-timering

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibrerar antalet iterationer med en enda uppvärmning eller en tidsbudget och returnerar `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Mäter mediantiden i mikrosekunder per körning för asynkrona arbetsbelastningar

### Deterministiska data och JSON-mått

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Genererar pseudorandoma bytesekvenser som kan reproduceras mellan benchmarktest
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Skapar standardiserade JSON-objekt för benchmarkresultat

Källkod och tester finns i [bench](https://atomgit.com/anydb/api/tree/main/bench).
