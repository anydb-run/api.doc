# bench

A performance microbenchmark helper library shared across sub-packages, providing an adaptive median timer, a deterministic test data builder, and JSON metric formatting utilities, with support for Native, Wasm, Wasm-GC, and JS targets.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Use the adaptive median timer to measure synchronous and asynchronous kernel latency, and emit unified structured metrics:

```moonbit
// Prepare deterministic input slices and run adaptive microbenchmark timing
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Emit JSON metrics in bytes-per-second throughput format
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## API Reference

### Adaptive Median Timing

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Calibrates iteration count via a single warm-up run or a time budget, and returns `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Measures per-round median microsecond latency for asynchronous workloads

### Deterministic Data and JSON Metrics

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Generates reproducible pseudo-random byte sequences across benchmark runs
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Constructs standard benchmark result JSON objects

See [bench](https://atomgit.com/anydb/api/tree/main/bench) for source code and tests.
