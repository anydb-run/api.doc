# lb

Biblioteca d'algorithmes de càrrega equilibrada i retrocés exponencial implementada íntegrament en MoonBit, sense dependències externes, compatible amb els objectius Native, Wasm-GC, Wasm i JS.

Aïlla el sondeig ponderat suau, l'aleatorització de probabilitat igual i ponderada, així com l'algoritme de retrocés exponencial truncat amb jitter; no depèn del rellotge del sistema ni d'una font d'aleatorietat, cosa que facilita les proves deterministes i la reutilització entre plataformes.

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configureu el retrocés exponencial i el programador de sondeig ponderat suau:

```moonbit
// Calcula el retard de la reintentació número attempt, subjecte a un límit màxim i a una estratègia de jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Crea un programador de sondeig ponderat suau segons els pesos
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calcula in situ l'ordre de failover del segment de nodes candidats
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmes i característiques

- Quan tots els nodes tenen el mateix pes, `Swrr` utilitza una via ràpida de sondeig per cursor de temps constant; quan els pesos difereixen, manté una distribució suau per evitar descàrregues consecutives als nodes de pes elevat
- `Swrr::order_subset`, `uniform_shuffle` i `weighted_shuffle` permeten reordenar in situ a partir d'un interval d'índexs, sense cap assignació addicional de segments
- `Backoff::delay_ms` utilitza operacions bit a bit per truncar el límit màxim i aritmètica amb `Int64` per evitar vessaments per desplaçament; admet els modes de jitter `None`, `Full` i `Equal`

## Documentació de les interfícies

### Retrocés exponencial truncat

- `Jitter`: enumeració dels modes de jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: construeix la configuració i calcula el retard en mil·lisegons

### Sondeig ponderat suau i barallat

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: construeix i reinicia l'estat del programador
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: selecciona el node següent o estableix l'ordre de prioritat per al segment de candidats
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: barallat sense reposició de probabilitat igual i ponderat

### Tipus d'error

- `LbError`: inclou `InvalidBackoff` i `InvalidWeights`, i proporciona el mètode `message()`

El codi font i les proves es troben a [lb](https://github.com/anydb-run/api/tree/main/lb).
