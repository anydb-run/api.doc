# bench

Een gedeelde prestatie-microbenchmarkhulpbibliotheek over subpakketten, die een adaptieve mediaantimer, een deterministische testdata-builder en JSON-metricsformatteringstools biedt, met ondersteuning voor Native, Wasm, Wasm-GC en JS targets.

## Gebruiksvoorbeelden

In `moon.pkg` importeren:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Meet de duur van synchrone en asynchrone kernels met de adaptieve mediaantimer en produceer uniforme gestructureerde metrics:

```moonbit
// Deterministische ingangs-slices voorbereiden en adaptieve microbenchmarktiming uitvoeren
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// JSON-metrics uitgeben in byte-doorvoerformaat
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Interfacetoelichting

### Adaptieve mediaantiming

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibreert het aantal iteraties via eenmalige opwarmronde of tijdsbudget en geeft `(median_us, xor_sink)` terug
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: meet de mediaan-duur in microsecondes per ronde voor asynchrone werkloads

### Deterministische data en JSON-metrics

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: genereert reproduceerbare pseudo-ervelige bytesequenties die consistent zijn over benchmarktests heen
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: bouwt standaard JSON-objecten voor benchmarkresultaten

Zie [bench](https://atomgit.com/anydb/api/tree/main/bench) voor broncode en tests.
