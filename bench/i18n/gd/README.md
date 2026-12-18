# bench

Leabharlann chuideachaidh airson beanch-mharcadh mion-chuideachail coileanaidh a cho-roinn eadar fo-phacaidean, a’ toirt seachad tiomair meadhanachd inbheach, togair airson dàta deuchainn chinnteach, agus inneal foirmleachaidh comharran JSON, le taic do chinn-uidhe Native, Wasm, Wasm-GC is JS.

## Eisimpleir cleachdaidh

Roghnaich a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Cleachd an tiomair meadhanachd inbheach gus ùine nan cridheachan co-òrdanaichte is neo-cho-òrdanaichte a thomhas, agus cuir a-mach comharran structaraichte aonaichte:

```moonbit
// Ullich sliseag-inntrigidh chinnteach agus ruith beanch-mharcadh mion-ùine inbheach
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Cuir a-mach comharran JSON ann an cruth reata-sgaoilaidh bait
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Mìneachadh nan eadar-aghaidhean

### Tiomair meadhanachd inbheach

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: a’ dearbhadh àireamh nan itearachaidhean le aon chuairt theasachaidh no buidseit-ùine, agus a’ tilleadh `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: a’ tomhas ùine mhiocro-shèicand meadhanach gach cuairt airson luchd-obrach neo-cho-òrdanaichte

### Dàta cinnteach is comharran JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: a’ gineadh sreathan bait pseudo-shuaimhneach a ghabhas ath-riochdachadh thar deuchainnean beanch-mharcachaidh
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: a’ togail oidean JSON àbhaisteach airson toraidhean beanch-mharcachaidh

Faic [bench](https://atomgit.com/anydb/api/tree/main/bench) airson a’ chòd tùsail agus na deuchainnean.
