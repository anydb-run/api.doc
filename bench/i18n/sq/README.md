# bench

Bibliotekë ndihmëse e përbashkët midis nënbashkëve për mikrobazë performanse; ofron kronometër mediane adaptive, konstruktor i të dhënave deterministe për testim dhe mjet formattiimi treguesish JSON, me mbështetje për qëllimet Native, Wasm, Wasm-GC dhe JS.

## Shembull përdorimi

Hyje në `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Përdor kronometër mediane adaptive për të matur kohën e bërthorave sinkrone dhe asinkrone, dhe del me tregues të përbashkët të strukturuar:

```moonbit
// Përgatit sllica hyrjeje deterministe dhe ekzekuton kohëzimmëri mikrobaze adaptive
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Del tregues JSON në format fluksi byte-esh
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Shpjegim interfaqeje

### Kohëzimmëri mediane adaptive

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: përmes një ngrohjeje të vetme ose buxheti kohor kalibron numrin e iteracioneve dhe kthen `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mat kohën mediane në mikrosekonda për çdo raund të ngarkesës së punimeve asinkrone

### Të dhëna deterministe dhe tregues JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: gjeneron sekuencë pseudo-të rastësishme byte-eshme të ripërsëritshme përmes testeve bazë
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: ndërtues objekte standarde JSON për rezultate bazë

Kodi burimor dhe testet shihni [bench](https://atomgit.com/anydb/api/tree/main/bench).
