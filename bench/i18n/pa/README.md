# bench

ਕ੍ਰਾਸ-ਸਬਪੈਕ ਸਾਂਝੇ ਕਰਨਯੋਗ ਪ੍ਰਦਰਸ਼ਨ ਮਾਈਕਰੋ-ਬੈਂਚਮਾਰਕ ਸਹਾਇਕ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ ਅਨੁਕੂਲੀ ਮੱਧਿਕਾ ਟਾਈਮਰ, ਨਿਰਧਾਰਤ ਪਰੀਖਣ ਡਾਟਾ ਬਿਲਡਰ ਅਤੇ JSON ਮੈਟ੍ਰਿਕਸ ਫਾਰਮੈਟ ਕਰਨ ਵਾਲੇ ਟੂਲ ਪ੍ਰਦਾਨ ਕਰਦੀ ਹੈ, ਅਤੇ Native, Wasm, Wasm-GC ਤੇ JS ਟਾਰਗੇਟਾਂ ਦਾ ਸਮਰਥਨ ਕਰਦੀ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਸ਼ਾਮਲ ਕਰੋ:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

ਅਨੁਕੂਲੀ ਮੱਧਿਕਾ ਟਾਈਮਰ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਸਿੰਕਰੋਨਸ ਅਤੇ ਐਸਿੰਕਰੋਨਸ ਕਰਨਲ ਦੇ ਸਮਾਂ-ਖਪਤ ਨੂੰ ਮਾਪੋ, ਅਤੇ ਇਕਸਾਰ ਸੰਰਚਿਤ ਮੈਟ੍ਰਿਕਸ ਆਉਟਪੁੱਟ ਕਰੋ:

```moonbit
// ਨਿਰਧਾਰਤ ਇਨਪੁੱਟ ਸਲਾਈਸ ਤਿਆਰ ਕਰੋ ਅਤੇ ਅਨੁਕੂਲੀ ਮਾਈਕਰੋ-ਬੈਂਚਮਾਰਕ ਟਾਈਮਿੰਗ ਚਲਾਓ
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// ਬਾਈਟ ਥ੍ਰੁਪੁੱਟ ਫਾਰਮੈਟ ਵਿੱਚ JSON ਮੈਟ੍ਰਿਕਸ ਆਉਟਪੁੱਟ ਕਰੋ
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

### ਅਨੁਕੂਲੀ ਮੱਧਿਕਾ ਟਾਈਮਿੰਗ

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: ਇੱਕ ਵਾਰ ਵਾਰਮ-ਅੱਪ ਜਾਂ ਸਮਾਂ-ਬਜਟ ਰਾਹੀਂ ਇਟਰੇਸ਼ਨਾਂ ਦੀ ਗਿਣਤੀ ਕੈਲੀਬ੍ਰੇਟ ਕਰਦਾ ਹੈ ਅਤੇ `(median_us, xor_sink)` ਵਾਪਸ ਕਰਦਾ ਹੈ
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: ਐਸਿੰਕਰੋਨਸ ਵਰਕਲੋਡ ਦੇ ਹਰੇਕ ਰਾਊਂਡ ਦੀ ਮੱਧਿਕਾ ਮਾਈਕਰੋਸਕਿੰਡ ਸਮਾਂ-ਖਪਤ ਮਾਪਦਾ ਹੈ

### ਨਿਰਧਾਰਤ ਡਾਟਾ ਅਤੇ JSON ਮੈਟ੍ਰਿਕਸ

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: ਬੈਂਚਮਾਰਕਾਂ ਵਿੱਚ ਦੁਬਾਰਾ ਪੈਦਾ ਕੀਤੇ ਜਾ ਸਕਣ ਵਾਲੇ ਨਕਲੀ-ਯਾਦ੍ਰਿਚਛਿਕ ਬਾਈਟ ਸੀਕਵੈਂਸ ਤਿਆਰ ਕਰਦੇ ਹਨ
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: ਮਿਆਰੀ ਬੈਂਚਮਾਰਕ ਨਤੀਜਿਆਂ ਦੇ JSON ਆਬਜੈਕਟ ਬਣਾਉਂਦੇ ਹਨ

ਸੋਰਸ ਕੋਡ ਅਤੇ ਟੈਸਟ [bench](https://atomgit.com/anydb/api/tree/main/bench) ਵਿੱਚ ਦੇਖੋ।
