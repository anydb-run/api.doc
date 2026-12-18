# bench

Pirtûkxaneya alîkar a mîkrobenchmarkên performansê ya parvekirî di navbera binpakkiran de; demjimêrên navînî yên adaptîf, avakirvanên daneyên testê yên diyarker û amûrên formatkirina pîvanên JSON pêşkêş dike, û armancên Native, Wasm, Wasm-GC û JS piştgirî dike.

## Mînaka bikaranînê

Di `moon.pkg` de bixin:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Bi demjimêra navînî ya adaptîf dema navokî ya hevaheng û nehevaheng bipîvin û pîvanên avahîdar ên yekgirtî derxin:

```moonbit
// Parçeyên têketina diyarker amade bikin û demjimêra mîkrobenchmarka adaptîf pêk bînin
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Pîvanên JSON bi forma kapasîteya derbasbûna byteyan derxin
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Şiroveya rêberrûyiyan

### Demjimêra navînî ya adaptîf

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: bi yek germkirin an budajeya demê hejmara dubareyan sererast dike û `(median_us, xor_sink)` vedigerîne
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: dema navînî ya mîkroçirkeyan a her dorê ji bo barên kar ên nehevaheng dipîve

### Daneyên diyarker û pîvanên JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: rêzeyên byteyên na-tesadufî yên ku di navbera testên mîkrobenchmark de dikarin bên dubarekirin çêdike
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: objeyên JSON ên standard ên encamên mîkrobenchmarkê ava dike

Koda çavkanî û test li [bench](https://atomgit.com/anydb/api/tree/main/bench) hene.
