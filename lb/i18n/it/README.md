# lb

Libreria di algoritmi per il bilanciamento del carico e il backoff esponenziale, interamente implementata in MoonBit, senza dipendenze esterne e con supporto per i target Native, Wasm-GC, Wasm e JS.

Isola gli algoritmi di round-robin ponderato uniforme, mescolamento casuale equiprobabile e ponderato e backoff esponenziale troncato con jitter, senza vincoli all'orologio di sistema o a una sorgente casuale, per facilitare unit test deterministici e il riutilizzo multipiattaforma.

## Esempio di utilizzo

Aggiungere la libreria in `moon.pkg`:

```moonbit
import {
  "anydb/api/lb",
}
```

Configurare il backoff esponenziale e lo scheduler round-robin ponderato uniforme:

```moonbit
// Calcola il ritardo di riconnessione per il tentativo attempt, applicando il limite massimo e la strategia di jitter
let backoff = @lb.Backoff(base_ms=100, max_ms=5000, jitter=@lb.Jitter::Equal)
let wait_ms = backoff.delay_ms(2)

// Crea uno scheduler round-robin ponderato uniforme in base ai pesi
let swrr = @lb.Swrr([5, 1, 1])
let next_node = swrr.next()

// Calcola in-place l'ordine di failover della slice di nodi candidati
let tier = [0, 1, 2]
swrr.order_subset(tier)
```

## Algoritmi e caratteristiche

- Quando tutti i nodi hanno lo stesso peso, `Swrr` usa il percorso rapido di round-robin con cursore a tempo costante; con pesi diversi, mantiene una distribuzione regolare ed evita che i nodi con peso elevato vengano selezionati in raffiche consecutive
- `Swrr::order_subset`, `uniform_shuffle` e `weighted_shuffle` supportano tutti il riordino in-place su intervalli di indici, senza allocare slice aggiuntive
- `Backoff::delay_ms` applica un limite massimo tramite operazioni bit a bit e usa l'aritmetica `Int64` per evitare overflow negli shift, con supporto per le modalità di jitter `None`, `Full` ed `Equal`

## Descrizione delle interfacce

### Backoff esponenziale troncato

- `Jitter`: enumerazione delle modalità di jitter (`None`, `Full`, `Equal`)
- `Backoff(base_ms?, max_ms?, jitter?)` / `delay_ms(attempt, rand_uint64?)`: crea la configurazione e calcola il ritardo di backoff in millisecondi

### Round-robin ponderato uniforme e mescolamento

- `Swrr(weights)` / `is_all_unit_weight()` / `reset()`: creazione e ripristino dello stato dello scheduler
- `Swrr::next(eligible?)` / `Swrr::order_subset(indices, start?, end?)`: seleziona il nodo successivo o determina una sequenza di priorità per la slice di candidati
- `uniform_shuffle(indices, rand_int, start?, end?)` / `weighted_shuffle(indices, weight_of, rand_int64, start?, end?)`: mescolamento equiprobabile e ponderato senza reinserimento

### Tipi di errore

- `LbError`: comprende `InvalidBackoff` e `InvalidWeights` e fornisce il metodo `message()`

Per il codice sorgente e i test, vedere [lb](https://github.com/anydb-run/api/tree/main/lb).
