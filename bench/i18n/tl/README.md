# bench

Libreria ng mikro-benchmark na nakabahagi sa mga subpackage, naglalaman ng adaptive median timer, deterministic na test data builder, at JSON metric formatting tool; sumusuporta sa Native, Wasm, Wasm-GC, at JS na target.

## Mga Halimbawa ng Paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Gamitin ang adaptive median timer upang sukatin ang oras ng sync at async kernel, at i-outputs ang unified structured metric:

```moonbit
// Ihanda ang deterministic na input slice at mag-run ng adaptive micro-benchmark timing
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// I-output ang JSON metric sa byte throughput format
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Mga Interface

### Adaptive Median Timing

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Icalibrate ang bilang ng iterasyon gamit ang single warmup o time budget, at bumalik ang `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Sukatin ang per-round median microsecond na oras ng async workload

### Deterministic na Data at JSON Metric

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Gumawa ng reproducible na pseudo-random na byte sequence sa pagitan ng mga benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Gumawa ng standard na benchmark result JSON object

Ang source code at tests ay makikita sa [bench](https://atomgit.com/anydb/api/tree/main/bench).
