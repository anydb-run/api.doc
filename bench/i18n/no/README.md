# bench

Felles ytelses-mikrobenchmark-hjelpebibliotek tverrgående underpakker, som tilbyr adaptiv median-tidsmåler, deterministisk testdata-bygget og JSON-metrikkgenerator, med støtte for Native-, Wasm-, Wasm-GC- og JS-mål.

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Bruk adaptiv median-tidsmåler for å måle synkron og asynkron kjernetid, og skriv ut felles strukturell metrikk:

```moonbit
// Forbered deterministiske inngangsslice og utfør adaptiv mikrobenchmark
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Skriv ut JSON-metrikk i bytegjennomstrømningsformat
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Grensesnittbeskrivelse

### Adaptiv median-tidmåling

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibrerer antall iterasjoner ved enkeltforvarming eller tidsbudsjett og returnerer `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Måler median-mikrosekundtid per runde for asynkrone arbeidslast

### Deterministiske data og JSON-metrikk

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Genererer reproduserbare pseudotilfeldige byte-sekvenser tverrgående benchmarktest
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Bygger standard benchmarkresultat som JSON-objekt

Kildekode og tester finnes i [bench](https://atomgit.com/anydb/api/tree/main/bench).
