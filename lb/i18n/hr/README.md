# lb

Biblioteka algoritama za uravnoteženje opterećenja i eksponencijalno produljivanje čekanja, u potpunosti implementirana u MoonBitu, bez vanjskih ovisnosti, s podrškom za ciljeve Native, Wasm-GC, Wasm i JS.

Izdvaja algoritme glatkog ponderiranog kružnog raspoređivanja, nasumičnog miješanja s jednakim vjerojatnostima i ponderiranog nasumičnog miješanja te skraćenog eksponencijalnog produljivanja čekanja s jitterom, bez vezanja uz sustavski sat ili izvor slučajnosti, čime se olakšavaju determinističko jedinično testiranje i ponovna upotreba na različitim platformama.

## Primjer upotrebe

Dodajte u `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurirajte eksponencijalno produljivanje čekanja i raspoređivač s glatkim ponderiranim kružnim raspoređivanjem:

```moonbit
// Izračunaj kašnjenje ponovnog povezivanja za attempt. pokušaj, ograniči ga gornjom granicom i primijeni strategiju slučajnog odstupanja
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Stvori raspoređivač za glatko ponderirano kružno raspoređivanje prema težinama
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Izračunaj redoslijed preuzimanja u slučaju kvara izravno unutar isječka čvorova kandidata
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmi i značajke

- `Swrr` kada svi čvorovi imaju jednake težine koristi brzu putanju kružnog odabira pomoću kursora u konstantnom vremenu; pri nejednakim težinama održava glatku raspodjelu i sprječava uzastopne nalete čvorova s visokom težinom
- `Swrr::order_subset`, `uniform_shuffle` i `weighted_shuffle` podržavaju preuređivanje na mjestu unutar raspona indeksa, bez dodatnih alokacija isječaka
- `Backoff::delay_ms` koristi bitovne operacije za skraćivanje gornje granice i `Int64` aritmetiku za sprječavanje prelijevanja pomaka, podržava `None`, `Full` i `Equal` jitter

## Opis sučelja

### Skraćeni eksponencijalni backoff

- `Jitter`: enumeracija načina jittera (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: konstruira konfiguraciju i izračunava milisekunde backoffa

### Glatko ponderirano kružno posluživanje i miješanje

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: konstruiranje i resetiranje stanja raspoređivanja
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: odabir sljedećeg čvora ili određivanje redoslijeda prioriteta za kandidatni isječak
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: jednako težinsko i ponderirano miješanje bez zamjene

### Tipovi pogrešaka

- `LbError`: sadrži `InvalidBackoff` i `InvalidWeights`, pruža metodu `message()`

Izvorni kod i testovi dostupni su u [lb](https://github.com/anydb-run/api/tree/main/lb).
