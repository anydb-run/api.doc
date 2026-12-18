# peer

Libreria generica di gestione connessioni ad alta disponibilità per multi-peer, che offre selezione di strategie di bilanciamento del carico, backoff esponenziale con cooldown e circuit breaker, fusione della riconnessione single-flight, stabilizzazione incrociata per la creazione di connessioni e failover idempotente e sicuro.

Adatta a scenari con più nodi peer di PostgreSQL, Valkey o qualsiasi servizio stateless, disaccoppia la gestione delle connessioni dalle policy di sicurezza per letture e scritture: la riconnessione e il retry vengono eseguiti solo quando il chiamante indica esplicitamente l'idempotenza dell'operazione (`retry=true`) e la causa del fallimento è una disconnessione a livello di trasporto, evitando la riesecuzione silenziosa di comandi di scrittura.

## Esempio di utilizzo

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Configurare l'elenco dei peer, la strategia di round-robin ponderato e il ritardo di stabilizzazione incrociata:

```moonbit
// Analizza le stringhe dei peer (se la porta non è specificata esplicitamente, viene utilizzata default_port)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Abilitare retry=true solo per operazioni di sola lettura o idempotenti, consentendo di passare al peer successivo e riprovare in caso di disconnessione
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmi e prestazioni

- Bilanciamento del carico: `Order` supporta un fast path che salta l'ordinamento quando i pesi sono uguali e non ci sono nodi in cooldown; `RoundRobin` implementa un round-robin ponderato e un fast path a costo costante per singolo nodo, distribuendo uniformemente il traffico ad alto peso secondo i livelli di priorità; `Random` effettua un campionamento basato sulla somma cumulativa dei pesi non nulli
- Backoff esponenziale con cooldown: i peer che subiscono fallimenti consecutivi vengono evitati con un tempo di cooldown che raddoppia progressivamente, con un massimo limitato da `max_cooldown_ms`; il contatore del cooldown viene resettato al successo della riconnessione
- Stabilizzazione incrociata per la creazione di connessioni: quando `hedge_ms` è positivo, se la chiamata principale supera la soglia di hedge senza riuscire a stabilire la connessione, vengono avviati in anticipo i nodi di riserva per competere nella creazione della connessione; il primo a riuscirci assume la connessione e annulla il ramo più lento
- Riconnessione single-flight in concorrenza: riutilizza [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); quando più coroutine attivano contemporaneamente la riconnessione dopo una disconnessione, vengono automaticamente fuse in un'unica operazione di creazione della connessione

## Descrizione delle interfacce

### Analisi dei nodi e strategie di selezione

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definiscono e analizzano in batch i nodi peer, supportando i formati IPv4, nomi di dominio e `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Stabilizzazione incrociata e gestore delle connessioni

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: insieme di peer e configurazioni per backoff e hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: avvia chiamate in sequenza o concorrenti con stabilizzazione incrociata secondo la sequenza di selezione di `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, fornisce il metodo `message()`

## Test del container locale

È possibile utilizzare le configurazioni dei container nella directory per simulare il crash di un nodo e il failover in tempo reale; vedere [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
