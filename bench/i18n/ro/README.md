# bench

Bibliotecă auxiliară de micro-benchmarking, partajată între subpachete, care oferă cronometre mediane adaptive, constructori de date de test deterministe și unelte de formatare a metricilor JSON, cu suport pentru ținte Native, Wasm, Wasm-GC și JS.

## Exemplu de utilizare

În `moon.pkg`, introduceți:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Folosiți cronometrul median adaptiv pentru a măsura latența nucleelor sincrone și asincrone și pentru a emite metrici structurate unitare:

```moonbit
// Pregătește o secvență de intrare deterministă și execută cronometrarea adaptivă a micro-benchmark-ului
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Afișează metrici JSON în format de debit pe byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Descrierea interfeței

### Cronometraj median adaptiv

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: calibrează numărul de iterații printr-o singură încălzire sau printr-un buget temporal și returnează `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: măsoară latența mediană (în microsecunde) pe rundă pentru sarcini de lucru asincrone

### Date deterministe și metrici JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generează secvențe pseudo-aleătoare de bytes reproducibile între testele de benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: construiește obiecte JSON standard pentru rezultatele de benchmark

Codul sursă și testele: [bench](https://atomgit.com/anydb/api/tree/main/bench).
