# bench

Współdzielona między podpakietami biblioteka pomocnicza do mikrobenchmarków wydajnościowych, oferująca adaptacyjny timer mediany, generator deterministycznych danych testowych oraz narzędzie do formatowania metryk JSON, z obsługą celów Native, Wasm, Wasm-GC i JS.

## Przykład użycia

Import w `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Wymierzenie czasu synchronicznych i asynchronicznych rdzeni za pomocą adaptacyjnego timera mediany oraz wygenerowanie ujednoliconych, strukturalnych metryk:

```moonbit
// Przygotowanie deterministycznego wejściowego wycinka i wykonanie adaptacyjnego pomiaru mikrobenchmarku
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Wygenerowanie metryk JSON w formacie przepustowości bajtowej
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Opis interfejsu

### Adaptacyjny pomiar mediany

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibruje liczbę iteracji poprzez pojedyncze rozgrzanie lub budżet czasowy i zwraca `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mierzy medianowy czas w mikrosekundach na rundę dla asynchronicznych obciążeń

### Deterministyczne dane i metryki JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generują odtwarzalną sekwencję pseudolosowych bajtów spójną między benchmarkami
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: budują standardowy obiekt JSON wyników benchmarku

Źródło i testy znajdują się w [bench](https://atomgit.com/anydb/api/tree/main/bench).
