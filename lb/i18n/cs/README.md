# lb

Knihovna algoritmů pro vyvažování zatížení a exponenciální backoff implementovaná čistě v MoonBitu, bez externích závislostí, s podporou cílů Native, Wasm-GC, Wasm a JS.

Vyčleňuje algoritmy plynulého váženého round-robinu, rovnoměrného a váženého náhodného míchání a useknutého exponenciálního backoffu s jitterem. Neváže se na systémové hodiny ani zdroj náhodnosti, což usnadňuje deterministické jednotkové testy a opakované použití napříč platformami.

## Příklady použití

Přidejte do `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Nakonfigurujte exponenciální backoff a plánovač plynulého váženého round-robinu:

```moonbit
// Vypočte zpoždění pro pokus o opětovné připojení s indexem attempt, omezené horní hranicí a upravené strategií jitteru
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Vytvoří plánovač plynulého váženého round-robinu podle vah
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Vypočte na místě pořadí přepnutí při selhání pro výřez kandidátních uzlů
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmy a vlastnosti

- `Swrr` používá rychlou cestu round-robinu s kurzorem a konstantní časovou složitostí, pokud mají všechny uzly stejnou váhu; při nerovných vahách zachovává plynulé rozložení a zabraňuje souvislým shlukům výběrů uzlů s vysokou vahou
- `Swrr::order_subset`, `uniform_shuffle` a `weighted_shuffle` podporují přeskupení na místě v rozsahu indexů, bez přidělení dalších výřezů
- `Backoff::delay_ms` používá bitové operace k oříznutí horní meze a aritmetiku `Int64` k zabránění přetečení při bitovém posunu a podporuje jitter `None`, `Full` a `Equal`

## Popis rozhraní

### Oříznutá exponenciální prodleva

- `Jitter`: výčet režimů jitteru (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: vytvoření konfigurace a výpočet doby prodlevy v milisekundách

### Plynulé vážené cyklické plánování a zamíchávání

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: vytvoření a resetování stavu plánování
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: výběr dalšího uzlu nebo stanovení prioritního pořadí pro výřez kandidátů
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: rovnoměrné a vážené zamíchávání bez vracení

### Typy chyb

- `LbError`: obsahuje `InvalidBackoff` a `InvalidWeights` a poskytuje metodu `message()`

Zdrojový kód a testy najdete v [lb](https://github.com/anydb-run/api/tree/main/lb).
