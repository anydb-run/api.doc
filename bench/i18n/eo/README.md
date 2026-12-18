# bench

Helpa biblioteko por rendimentaj mikrobencmarkoj, kundividata inter subpaketoj; provizas adaptan medianan tempigilon, determinisman konstruilon de testaj datumoj kaj JSON-ilon por formatado de indikiloj; subtenas la celojn Native, Wasm, Wasm-GC kaj JS.

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Uzu la adaptan medianan tempigilon por mezuri la daŭron de sinkronaj kaj asinkronaj kernoj, kaj eligu unuigitajn strukturitajn indikilojn:

```moonbit
// Preparu determinisman enigan tranĉaĵon kaj plenumu adaptan mikrobencmarkan tempigon
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Eligu JSON-indikilojn laŭ la formato de baita trafluado
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Interfaca priskribo

### Adaptana mediana tempigo

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: per unu varmigado aŭ tempobuĝeta kalibrado determinas la nombron da iteracioj kaj returnas `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: mezuras la medianan mikrosekundan daŭron por ĉiu rondo de asinkrona laborkariko

### Deterministaj datumoj kaj JSON-indikiloj

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: generas pseŭdohazardajn baitajn sekvencojn reproducteblajn inter mikrobencmarkoj
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: konstruas normajn JSON-objektojn de mikrobencmarkaj rezultoj

La fontkodo kaj testoj troviĝas ĉe [bench](https://atomgit.com/anydb/api/tree/main/bench).
