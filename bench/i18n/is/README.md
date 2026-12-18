# bench

Hjálparefni fyrir úrkomulegar smásjöld, samþýtt milli undirmálaflokka, veitir sjálfvirk miðgildistímatæk, ákvarðanlegar prófatölumyndir og JSON-mælistíflutningsverkfæri, með stuðningi við Native, Wasm, Wasm-GC og JS markmið.

## Notadæmi

Leitað inn í `moon.pkg`:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Mæla samstillta og asynkróna kjarnatíma með sjálfvirku miðgildistímatæki og skreita út samræmdar uppgróðraðar mælingar:

```moonbit
// Undirbúa ákvarðanlegan inntakaskurð og framkvæma sjálfvirka smásjöldstímatöku
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Skreita úr JSON mælingum með gægulegri mögnun
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Grunnalýsing

### Sjálfvirkt miðgildistímatök

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Bestilla fjöldi ítrunana með einni upphitun eða tímaáætlan og skila `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Mæla miðgildis mikrósekúndatíma á hverja umferð asynkróns vinnuslags

### Ákvarðanleg gögn og JSON mælingar

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Munna ákvarðanlega hallhvífla gæguögn sem endurtekinleg er milli sjaldar
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Samaða staðlaðar sjaldarkokkar JSON hluta

Upprúnarkóða og prófanir sjá [bench](https://atomgit.com/anydb/api/tree/main/bench).
