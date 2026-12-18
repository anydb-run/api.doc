# lb

Ett bibliotek för lastbalansering och exponentiell tillbakadragningsalgoritm, helt implementerat i MoonBit utan externa beroenden, med stöd för målen Native, Wasm-GC, Wasm och JS.

Extraherade algoritmer för mjukviktad rundgång, uniform och viktad slumpmässig blandning samt trunkerad exponentiell tillbakadragningsalgoritm med jitter, utan bindning till systemklocka eller slumpkälla, för att underlätta deterministiska enhetstester och plattformsoberoende återanvändning.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurera exponentiell tillbakadragningsalgoritm och mjukviktad rundgångsschemaläggare:

```moonbit
// Beräkna fördröjningen för återanslutningsförsöket attempt, med övre gräns och jitter-strategi
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Skapa en mjukviktad rundgångsschemaläggare baserat på vikter
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Beräkna felöverföringsordningen för ett urval av kandidatanoder på plats
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmer och funktioner

- `Swrr` använder en konstant-tids snabb väg med markörrundgång när alla noders vikter är lika; vid olika vikter bibehålls en jämn fördelning för att undvika att noder med hög vikt anropas i sträckor
- `Swrr::order_subset`, `uniform_shuffle` och `weighted_shuffle` stöder alla omordning på plats baserat på indexintervall, utan extra allokering av slice
- `Backoff::delay_ms` använder bitoperationer för att trunkera den övre gränsen samt `Int64`-aritmetik för att förhindra skift-overflow, och stöder jitterlägena `None`, `Full` och `Equal`

## Gränssnittsbeskrivning

### Trunkerad exponentiell tillbakadragningsalgoritm

- `Jitter`: uppräkning för jitterlägen (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konstruera konfigurationer och beräkna tillbakadragningsdelay i millisekunder

### Mjukviktad rundgång och blandning

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: konstruera och återställa schemaläggningstillstånd
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: välj nästa nod eller fastställ prioritetsordning för ett kandidatintervall
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: likviktig respektive viktad slumpning utan återläggning

### Feltyper

- `LbError`: innehåller `InvalidBackoff` och `InvalidWeights` samt metoden `message()`

Källkod och tester finns i [lb](https://github.com/anydb-run/api/tree/main/lb).
