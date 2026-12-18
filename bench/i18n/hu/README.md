# bench

Csomagon átívelő, megosztott teljesítmény-mikrobenchmark-kiegészítő könyvtár, amely adaptív mediánidőzítőt, determinisztikus tesztaadat-építőt és JSON-mutatóformázó eszközt kínál, Native, Wasm, Wasm-GC és JS célokra.

## Példahasználat

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Az adaptív mediánidőzítővel méri a szinkron és aszinkron magműveletek időigényét, majd egységes, strukturált mutatókat ad ki:

```moonbit
// Determinisztikus bemeneti szelet elkészítése és adaptív mikrobenchmark-időzítés végrehajtása
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// JSON-mutatók kiadása bájtonkénti átviteli sebesség formátumban
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Felületi ismertető

### Adaptív mediánidőzítés

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: egyetlen előmelegítéssel vagy időkeret-alapú kalibrációval állítja be az iterációk számát, majd visszaadja a `(median_us, xor_sink)` értéket
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: megméri az aszinkronos munkaterhelés ciklusankenti medián mikroszekundumos időigényét

### Determinisztikus adatok és JSON-mutatók

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: olyan pszeudováletlen bájtsorozatot generál, amely benchmarkokon át reproduktálható
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: standard benchmarkeredményt tartalmazó JSON-objektumot épít fel

A forráskód és a tesztek itt érhetők el: [bench](https://atomgit.com/anydb/api/tree/main/bench).
