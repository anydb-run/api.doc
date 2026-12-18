# bench

'n Prestasie-mikrobensjien-hulplibrary wat tussen subpakkette gedeel word, met 'n aanpasbare mediaantydmetteur, 'n deterministiese toetsdatakonstrueerder en JSON-metriekformateringshulpmiddels; dit ondersteun Native-, Wasm-, Wasm-GC- en JS-doelwitte.

## Gebruiksvoorbeeld

Voeg dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Gebruik die aanpasbare mediaantydmetteur om die sinchroniese en asinkroniese kern-tydverbruik te meet, en lewer eenvormige gestruktureerde metrieke:

```moonbit
// Berei deterministiese invoerskyfies voor en voer die aanpasbare mikrobensjien-tydmetting uit
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Lewer JSON-metrieke in deurset-per-greep-formaat
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Koppelvlakbeskrywing

### Aanpasbare mediaantydmetting

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: kalibreer die aantal iterasies deur een opwarmpoort of tydbegroting en gee `(median_us, xor_sink)` terug
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: meet die mediaanmikrosekondes per ronde van asinkroniese werklaaie

### Deterministiese data en JSON-metrieke

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: genereer herhaalbare pseudowillekeurige greepreekse oor mikrobensjien-toetse
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: bou standaard JSON-objekte vir mikrobensjienresultate

Sien [bench](https://atomgit.com/anydb/api/tree/main/bench) vir bronkode en toetse.
