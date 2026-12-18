# lb

Čisto v MoonBite implementovaná knižnica algoritmov vyvažovania zaťaženia a exponenciálnej backoffy s nulovými externými závislosťami, ktorá zároveň podporuje ciele Native, Wasm-GC, Wasm aj JS.

Vytiahnuté algoritmy hladkého váženého round-robinu, rovnomerného aj váženého náhodného premiešania, ako aj odseknutej exponenciálnej backoffy s jitterom – nie sú viazané na systémové hodiny ani na zdroj náhodnosti, čo uľahčuje deterministické jednotkové testy aj opätovné použitie naprieč platformami.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurácia exponenciálnej backoffy a plánovača hladkého váženého round-robinu:

```moonbit
// Vypočíta oneskorenie pre opätovné pripojenie v poradí attempt, s hornou hranicou a aplikáciou stratégie jitteru
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Vytvorí plánovač hladkého váženého round-robinu podľa váh
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// In-place vypočíta poradie failoveru pre reznú množinu kandidátnych uzlov
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmy a vlastnosti

- `Swrr` – keď sú všetky váhy uzlov rovnaké, využíva rýchlu cestu round-robinu s konštantným časom pomocou kurzora; pri nerovných vážach zachováva hladké rozloženie a zabraňuje konkrétnemu uzlu s vysokou váhou v poradí prijímať požiadavky
- `Swrr::order_subset`, `uniform_shuffle` aj `weighted_shuffle` podporujú in-place preusporiadanie podľa intervalu indexov bez ďalšieho pridelenia rezu
- `Backoff::delay_ms` bitovými operáciami odstriháva hornú hranicu a aritmetikou `Int64` zabráni pretečeniu posunu; podporuje jitter `None`, `Full` aj `Equal`

## Popis rozhrania

### Ostrihané exponenciálne oneskorenie

- `Jitter`: enum režimov náhodných odchýlok (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: vytvorí konfiguráciu a vypočíta oneskorenie v ms

### Hladké vážené kolobehové rozdeľovanie a premiešanie

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`：konštrukcia a resetovanie stavu plánovača
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`：výber nasledujúceho uzla alebo zostavenie poradí priorít pre úsek kandidátov
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`：bezvratné zamiešanie s rovnakou váhou a vážené zamiešanie

### Typy chýb

- `LbError`：obsahuje `InvalidBackoff` a `InvalidWeights` a poskytuje metódu `message()`

Zdrojový kód a testy nájdete v [lb](https://github.com/anydb-run/api/tree/main/lb).
