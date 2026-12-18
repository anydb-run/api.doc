# lb

Bibliotekë algoritmesh për balancimin e ngarkesës dhe backoff eksponencial e implementuar tërësisht në MoonBit, pa varësi të jashtme, që mbështet njëkohësisht targetet Native, Wasm-GC, Wasm dhe JS.

Abstrakton smooth weighted round-robin, shuffle të rastësishëm uniform dhe të ponderuar, si dhe algoritmin e backoff-it eksponencial të cunguar me jitter; nuk lidhet me orën e sistemit ose burim rastësor, duke lehtësuar testet njësi deterministe dhe ripërdorimin ndër-platformë.

## Shembull përdorimi

Importohet në `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Konfigurimi i backoff-it eksponencial dhe i planifikuesit smooth weighted round-robin:

```moonbit
// Llogarit vonesën e rilidhjes për tentativën e attempt, e kufizuar nga një kufi maksimal dhe zbaton strategjinë e jitter-it
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Krijon planifikuesin smooth weighted round-robin sipas peshave
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Llogarit in-place rendin e failover-it për slice-in e nyjeve kandidate
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmet dhe veçoritë

- `Swrr` kur të gjitha peshat e nyjeve janë të barabarta ndjek rrugën e shpejtë të round-robin me kursor në kohë konstante; kur peshat nuk janë të barabarta mban shpërndarje të lëmuar, duke shmangur shpërthimet e njëpasnjëshme të nyjeve me peshë të lartë
- `Swrr::order_subset`, `uniform_shuffle` dhe `weighted_shuffle` të gjitha mbështesin rirenditjen in-place bazuar në intervalin e indekseve, pa alokim shtesë slice-i
- `Backoff::delay_ms` përdor operacione bitore për të kufizuar vlerën maksimale dhe aritmetikë `Int64` për të parandaluar mbivendosjen e zhvendosjes, mbështet jitter `None`, `Full` dhe `Equal`

## Përshkrimi i ndërfaqes

### Rezervimi eksponencial i kufizuar

- `Jitter`: numërim i modeve të jitter-it (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: ndërton konfigurimin dhe llogarit milisekondat e rezervimit

### Rrotullim i peshuar i lëmuar dhe përzierje

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: ndërton dhe rivendos gjendjen e planifikimit
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: zgjedh nyjen tjetër ose përcakton sekuencën e prioriteteve për prerjen e kandidatëve
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: përzierje pa zëvendësim me peshë të barabartë dhe të peshuar

### Llojet e gabimeve

- `LbError`: përmban `InvalidBackoff` dhe `InvalidWeights`, ofron metodën `message()`

Kodi burim dhe testet shihni te [lb](https://github.com/anydb-run/api/tree/main/lb).
