# lb

Tiszta MoonBit implementációjú terheléselosztó és exponenciális visszalépési algoritmus-könyvtár, nulla külső függőséggel, egyidejűleg támogatja a Native, Wasm-GC, Wasm és JS célokat.

Kivonja a simított súlyozott round-robin, az egyenletes valószínűségű és súlyozott véletlen keverés, valamint a jitterrel ellátott csonkolt exponenciális visszalépési algoritmusokat; nem kötődik rendszerórához vagy véletlenforráshoz, így alkalmas determinisztikus egységtesztekre és platformok közötti újrafelhasználásra.

## Használati példa

A `moon.pkg` fájlban importáld:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfiguráld az exponenciális visszalépési és simított súlyozott round-robin ütemezőt:

```moonbit
// Az attempt. újracsatlakozási késleltetés kiszámítása felső korláttal és jitter-stratégia alkalmazásával
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Súlyok szerinti simított súlyozott round-robin ütemező létrehozása
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// A jelölt csomópontok szeletének feladatátvételi sorrendjének helyben történő kiszámítása
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmusok és jellemzők

- A `Swrr` akkor, amikor minden csomópont súlya egyenlő, konstans idejű kurzoros round-robin gyorsútvonalat használ; nem egyenlő súlyok esetén megőrzi a simított eloszlást, elkerülve a nagy súlyú csomópontok egymás utáni hirtelen megjelenését
- A `Swrr::order_subset`, `uniform_shuffle` és `weighted_shuffle` egyaránt támogatja az indexek intervalluma alapján történő helyben átrendezést, további szeletallokáció nélkül
- A `Backoff::delay_ms` bitműveletekkel csonkított felső korlátot és `Int64`-aritmetikát használ a biteltolás túlcsordulásának megelőzésére, és támogatja a `None`, `Full` és `Equal` jitter módokat

## Interfészleírás

### Csonkított exponenciális visszatartás

- `Jitter`: a jitter módokat felsoroló típus (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konfiguráció létrehozása és a visszatartási idő milliszekundumban történő kiszámítása

### Sima súlyozott körforgásos ütemezés és keverés

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: az ütemezési állapot létrehozása és visszaállítása
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: kiválasztja a következő csomópontot, vagy prioritási sorrendet ad a jelöltek szeletjének
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: visszatevés nélküli, egyenlő súlyú és súlyozott keverés

### Hibatípusok

- `LbError`: az `InvalidBackoff` és `InvalidWeights` változatokat tartalmazza, és `message()` metódust biztosít

A forráskód és a tesztek a [lb](https://github.com/anydb-run/api/tree/main/lb) könyvtárban tekinthetők meg.
