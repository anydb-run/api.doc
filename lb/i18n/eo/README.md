# lb

Pura MoonBit-biblioteko de algoritmoj por ŝarĝekvibrigo kaj ekponencia reiro, sen eksteraj dependecoj, subtenanta samtempe la celojn Native, Wasm-GC, Wasm kaj JS.

Ekstraktas algoritmojn por glata peza rondvico, uniforma kaj peza hazarda miksa, kaj ĉapita ekponencia reiro kun ĝetotremo, ne ligitaj al sistematema horloĝo aŭ hazarda fonto, facilecanta determinismajn unuopajn testojn kaj transplatforman reuzon.

## Uzokzemplo

Enkondu en `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Agordu ekponencian reiron kaj glatan pezan rondvican planilon:

```moonbit
// Komputu la prokraston de la `attempt`-a rekonkto, ĉapitan per supralimo kaj kun ĝetotrema strategio
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Kreu glatan pezan rondvican planilon laŭ pezoj
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Komputu surloke la ĉasfalan translokan ordon de la nodoĉipo de kandidoj
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmoj kaj ecoj

- Kiam ĉiuj nodoj havas egalajn pezojn, `Swrr` iras la rapidan vojon de konstanta-tempa kursora rondvico; kiam pezoj ne egalas, ĝi gardas glatan distribuon, evitante kontinuan trufon de altepezaj nodoj.
- `Swrr::order_subset`, `uniform_shuffle` kaj `weighted_shuffle` ĉiuj subtenas surlokan reordonon baze de subindeksa intervalo, kun nula aldona ĉipalokado.
- `Backoff::delay_ms` uzas bitoperacion por trinki la supran limon kaj `Int64`-aritmetikon por eviti depluvon de deŝifto; subtenas `None`, `Full` kaj `Equal` jetrojn

## Interfacpriskribo

### Trinkita eksponenta retroiro

- `Jitter`: jetro-reĝima enumeracio (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konstrui agordon kaj kalkuli la retroiran daŭron en milisekundoj

### Glata peza rondo kaj baraktado

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: konstrui kaj rekunmeti la disponigan staton
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: elekti la sekvantan nodon aŭ fiksi prioritatan sekvon por kandida tranco
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: senrepeta egopeza kaj peza baraktado

### Erortipoj

- `LbError`: enhavas `InvalidBackoff` kaj `InvalidWeights`, ofertas la metodon `message()`

Fontkodo kaj testoj videblas ĉe [lb](https://github.com/anydb-run/api/tree/main/lb).
