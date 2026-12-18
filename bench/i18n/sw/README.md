# bench

Kituo cha kusaidia cha microbenchmark cha utendaji kinachoshirikiwa kati ya vipaki vidogo, kinachotoa saa ya wastani wa kati inayojitumika, jenga la data za majaribio zinazotabirika na zana za kuandaa vipimo vya JSON, kinachouliza malengo ya Native, Wasm, Wasm-GC na JS.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Tumia saa ya wastani wa kati inayojitumika kupima muda unaotumika na kiini cha synchronous na asynchronous, kisha toa vipimo vya muundo ulio sawa:

```moonbit
// Andaa orodha ya inputi zinazotabirika na utekeleze upimaji wa microbenchmark unaojitolea
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Toa vipimo vya JSON kwa muundo wa mwingiliano wa byte
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Maelezo ya kiolesura

### Saa ya wastani wa kati inayojitumika

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: huamua idadi ya iteresheni kupitia upangaji wa kuipasha joto mara moja au bajeti ya muda, kisha hurudisha `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: hupima muda wa microsecondi wa wastani wa kati wa kila mzunguko wa mzigo wa kazi wa asynchronous

### Data zinazotabirika na vipimo vya JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: huzalisha mfuatano wa byte za bandia unaoonekana tena katika majaribio tofauti ya benchmark
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: huunda vitu vya JSON vya kawaida vya matokeo ya benchmark

Msimbo chanzo na majaribio vipo katika [bench](https://atomgit.com/anydb/api/tree/main/bench).
