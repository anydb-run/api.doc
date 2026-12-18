# lru

Una libreria di cache LRU generica e ad alte prestazioni, implementata interamente in MoonBit, con supporto sia per il target Native sia per Wasm-GC.

Adotta un progetto basato su un array statico di indici, sugli indici di una lista doppiamente concatenata e su una lista di riciclo degli slot liberi: dopo il riscaldamento, lettura, scrittura ed espulsione avvengono in tempo costante ammortizzato, senza allocazioni frequenti di oggetti nodo; in caso di espulsione o eliminazione delle voci oppure di riduzione della capacità, i riferimenti a chiavi e valori vengono azzerati automaticamente per consentirne il tempestivo recupero da parte del GC.

## Esempio di utilizzo

Importare il pacchetto in `moon.pkg`:

```moonbit
import {
  "anydb/api/lru",
}
```

Creare una cache a capacità fissa, promuovere le voci in caso di hit durante la consultazione e riservare esplicitamente slot per l'espulsione:

```moonbit
// Crea una cache con capacità massima e vi inserisce coppie chiave-valore
let cache : @lru.Lru[String, Int] = @lru.Lru(2)
let _ = cache.put("first", 1)
let _ = cache.put("second", 2)

// In caso di hit, la lettura sposta la voce all'estremità di uso più recente, mentre peek ne preserva l'ordine originale
let _ = cache.get("first")
let evicted = cache.put("third", 3)

// Prima di inserire una nuova voce, è possibile espellere in anticipo quella meno usata di recente, così da accorpare i costi di pulizia esterna
let pre_evict = cache.evict_if_full()
```

## Progettazione e prestazioni

- Internamente, la lista doppiamente concatenata è gestita tramite indici interi anziché puntatori heap, riducendo il carico di scansione del GC e migliorando la località della cache
- La lista degli slot liberi, insieme all'indice `Map[K, Int]`, garantisce complessità temporale costante per `get`, `put` e `remove`
- Fornisce `evict_if_full()` e `pop_lru()`, consentendo ai livelli superiori (ad esempio, la cache dei prepared statement di PostgreSQL) di accorpare nello stesso round trip di rete i messaggi di chiusura degli statement quando avviene un'espulsione
- Supporta la regolazione dinamica della capacità a runtime (`resize`) e una modalità disabilitata con capacità zero

## Descrizione delle API

### Costruzione e consultazione della capacità

- `Lru(capacity)`: costruisce la cache in base al numero massimo di voci; una capacità non positiva disabilita automaticamente il comportamento di caching
- `capacity()` / `length()` / `is_empty()` / `resize(new_capacity)`: consultano o riducono dinamicamente la capacità; in caso di superamento del limite, restituiscono l'elenco delle voci espulse in ordine LRU

### Operazioni di lettura, scrittura ed espulsione

- `get(key)` / `peek(key)` / `contains(key)`: ricercano una voce; solo `get` aggiorna l'ordine di utilizzo recente
- `peek_mru()` / `peek_lru()`: ispezionano le voci in testa e in coda senza modificarne l'ordine
- `iter()`: itera sulle coppie chiave-valore in ordine dalla più recentemente usata alla meno recentemente usata
- `put(key, val)` / `get_or_insert(key, init)`: scrivono una voce o ne eseguono l'inizializzazione differita; a capacità esaurita, restituiscono la vecchia coppia chiave-valore espulsa
- `evict_if_full()` / `pop_lru()` / `remove(key)` / `clear()`: consentono di espellere con precisione, eliminare una singola voce o reimpostare la memoria interna

Per il codice sorgente e i test, vedere [lru](https://atomgit.com/anydb/api/tree/main/lru).
