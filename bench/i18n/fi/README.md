# bench

Alipakkeiden välillä jaettu suorituskyky-mikrobenchmarkointiapulaiskirjasto, joka tarjoaa adaptiivisen mediaaniajanmittarin, deterministisen testidatan rakentajan ja JSON-mittausten muotoittelutyökalut. Tukee Native-, Wasm-, Wasm-GC- ja JS-kohdevaihtoehtoja.

## Käyttötapa

Tuo `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

Käytä adaptiivista mediaaniajanmittaria mittaamaan synkronisten ja asynkronisten ydinkoodien kuluja sekä tulosta yhdenmukaiset rakenteelliset mittaukset:

```moonbit
// Valmistella deterministinen syöttöviilu ja suorittaa adaptiivinen mikrobenchmarkointi
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// Tulosta JSON-mittaukset tavutuhannon muodossa
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## Rajapinnan kuvaus

### Adaptiivinen mediaaniajanmittaus

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: Kalibroi iteratioiden määrän kerran esilämityksellä tai aikabudjettiin ja palauttaa `(median_us, xor_sink)`
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: Mittaa asynkronisten työkuormien kierokohtaisen mediaanin mikrosekunneissa

### Deterministinen data ja JSON-mittaukset

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: Luo benchmarkien välillä toistettavan pseudosatuksen tavusekvenssin
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: Rakentaa standardin benchmarkituloksia kuvaavan JSON-olion

Lähdekoodi ja testit löytyvät kohdasta [bench](https://atomgit.com/anydb/api/tree/main/bench).
