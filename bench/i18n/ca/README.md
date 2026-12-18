# bench

Biblioteca d'auxili de microbenchmark de rendiment compartida entre subpaquets, que ofereix temporitzadors de mediana adaptativa, constructors de dades de prova deterministes i eines de format de mètriques JSON, amb suport per a objectius Native, Wasm, Wasm-GC i JS.

## Exemple d'ús

Importació a `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Mesura el temps de nucli síncron i asíncron mitjançant el temporitzador de mediana adaptativa i emet mètriques estructurades unificades:

```moonbit
// Prepara talls d'entrada deterministes i executa el cronometratge de microbenchmark adaptatiu
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Emet mètriques JSON en format de rendiment per byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Descripció de la interfície

### Cronometratge de mediana adaptatiu

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: calibra el nombre d'iteracions mitjançant una sola preescalfada o un pressupost temporal i retorna `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mesura el temps en microsegons de la mediana per ronda de càrregues de treball asíncrones

### Dades deterministes i mètriques JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: genera seqüències de bytes pseudoaleatoris reproducibles entre proves de benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: construeix objectes JSON estàndard de resultats de benchmark

El codi font i les proves es troben a [bench](https://atomgit.com/anydb/api/tree/main/bench).
