# bench

Hjæpebibliotek til ydeevne-mikrobenchmarking, der deles på tværs af subpakker. Biblioteket tilbyder en adaptiv median-tidsmåler, en deterministisk bygger til testdata og et JSON-måleformatværktøj, og understøtter målene Native, Wasm, Wasm-GC og JS.

## Brugseksempel

Indfør i `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Brug den adaptive median-tidsmåler til at måle forbrugstid for synkrone og asynkrone kerner og udskriv ensartede strukturerede målinger:

```moonbit
// Forbered deterministiske input-arrays og udfør adaptiv mikrobenchmark-tidsmåling
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Udskriv JSON-målinger i byte-gennemstrømningsformat
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Grænsefladebeskrivelse

### Adaptiv median-tidsmåling

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibrerer antallet af iterationer via én opvarmningskørsel eller et tidsbudget og returnerer `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Måler den mediannede mikrosekunderpr. runde for asynkrone arbejdsbelastninger

### Deterministiske data og JSON-målinger

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Genererer pseudotilfældige bytesekvenser, der kan gengives på tværs af benchmarktest
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Bygger standard-JSON-objekter for benchmarkresultater

Se kildekode og test i [bench](https://atomgit.com/anydb/api/tree/main/bench).
