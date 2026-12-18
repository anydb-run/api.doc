# bench

Hjelpelibrary for ytelsesmikrobenchmarking som kan delast mellom subpakkar, med adaptiv median-tidtakar, deterministisk testdatabyggjar og JSON-målformattering. Støttar Native, Wasm, Wasm-GC og JS som mål.

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Mål tida til synkron og asynkron kjernefunksjonalitet med den adaptive median-tidtakaren, og skriv ut einsarta strukturerte mål:

```moonbit
// Gjer klar deterministiske inndatasnuttar og køyr adaptiv mikrobenchmark-tidtaking
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Skriv ut JSON-mål i bytegjennomstrøymingsformat
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Grensesnittskjering

### Adaptiv median-tidtaking

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibrerer iterasjonstalet med éin oppvarmingsrunde eller eit tidsbudsjett og returnerer `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Måler median-tida i mikrosekund per runde for asynkron arbeidsbelastning

### Deterministiske data og JSON-mål

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Genererer pseudotilfeldige bytesekvensar som er reproduserbare på tvers av benchmarkar
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Lagar standard JSON-objekt for benchmarkresultat

Kjeldekode og testar finn du i [bench](https://atomgit.com/anydb/api/tree/main/bench).
