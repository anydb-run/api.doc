# lb

O bibliotecă de echilibrare a sarcinii și backoff exponențial, implementată exclusiv în MoonBit, fără dependențe externe, cu suport simultan pentru țintele Native, Wasm-GC, Wasm și JS.

Extrage algoritmii de round-robin ponderat netezit, amestecare aleatoare echiprobabilă și ponderată, precum și backoff exponențial trunchiat cu jitter, fără a-i lega de ceasul sistemului sau de o sursă de numere aleatoare, facilitând testarea unitară deterministă și reutilizarea pe mai multe platforme.

## Exemplu de utilizare

Importați biblioteca în `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configurați backoff-ul exponențial și planificatorul de round-robin ponderat netezit:

```moonbit
// Calculează întârzierea celei de-a attempt-a reconectări, plafonată la limita maximă și ajustată conform strategiei de jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Creează un planificator de round-robin ponderat netezit pe baza ponderilor
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calculează pe loc ordinea de failover pentru slice-ul de noduri candidate
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmi și caracteristici

- `Swrr` folosește o cale rapidă de round-robin cu cursor în timp constant atunci când toate nodurile au ponderi egale; pentru ponderi inegale, menține o distribuție echilibrată, evitând rafalele de selecții consecutive ale nodurilor cu pondere mare
- `Swrr::order_subset`, `uniform_shuffle` și `weighted_shuffle` acceptă toate rearanjarea pe loc pe baza unui interval de indici, fără a aloca slice-uri suplimentare
- `Backoff::delay_ms` folosește operații pe biți pentru trunchierea limitei superioare și aritmetică `Int64` pentru a preveni depășirea la operațiile de deplasare, cu suport pentru jitter `None`, `Full` și `Equal`

## Descrierea interfețelor

### Backoff exponențial trunchiat

- `Jitter`: enumerare a modurilor de jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: construiește configurația și calculează durata de backoff în milisecunde

### Round-robin ponderat netezit și amestecare

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: construiește și resetează starea planificatorului
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: selectează următorul nod sau stabilește secvența de priorități pentru slice-ul de candidați
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: amestecare echiprobabilă și ponderată, fără reintroducere

### Tipuri de erori

- `LbError`: include `InvalidBackoff` și `InvalidWeights` și oferă metoda `message()`

Codul sursă și testele se găsesc în [lb](https://github.com/anydb-run/api/tree/main/lb).
