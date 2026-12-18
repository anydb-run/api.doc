# peer

Bibliotecă generică de gestionare a conexiunilor de înaltă disponibilitate pentru multiple noduri pereche, care oferă selectarea strategiei de echilibrare a încărcării, întreruperea circuitului cu răcire prin backoff exponențial, fuziunea reconectărilor singleflight, stabilirea conexiunilor cu hedging intercalat și comutarea la eroare idempotentă și sigură.

Se aplică scenariilor cu multiple noduri pereche PostgreSQL, Valkey sau orice server fără stare, decuplând gestionarea conexiunilor de politica de siguranță a citirii/scrierii: reconectarea și reîncercarea se execută numai când apelantul marchează explicit operația ca fiind idempotentă (`retry=true`) și cauza eșecului este deconectarea la nivel de transport, evitându-se rejucarea silențioasă a comenzilor de scriere.

## Exemplu de utilizare

În `moon.pkg` se importă:

```moonbit
import {
  "anydb/api/peer",
}
```

Configurarea listei cu mai mulți parteneri, a strategiei de round-robin ponderat lin și a întârzierii de hedging eșalonat:

```moonbit
// Analizează șirul partenerului (se folosește default_port când portul nu este specificat explicit)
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

// Activează retry=true doar pentru operații doar-citire sau idempotente, permițând comutarea la următorul partener pentru reîncercare după deconectare
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmi și performanță

- Echilibrarea încărcării: `Order` acceptă o cale rapidă care sare peste sortare când ponderile sunt egale și nu există noduri în răcire; `RoundRobin` implementează round-robin ponderat lin și o cale rapidă constantă pentru un singur nod, distribuirea uniformă a traficului cu pondere mare pe niveluri de prioritate; `Random` eșantionează pe baza acumulării ponderilor nenule
- Răcire cu backoff exponențial: partenerii care eșuează consecutiv sunt evitați cu timpi de răcire care se dublează, limita fiind impusă de `max_cooldown_ms`, iar contorul de răcire se resetează după o reconectare reușită
- Stabilirea conexiunilor cu hedging intercalat: când `hedge_ms` este pozitiv, dacă apelul principal depășește pragul de hedging fără a fi stabilit conexiunea, se lansează în avans noduri de rezervă care concurează la stabilirea conexiunii, primul care reușește preia conexiunea și anulează ramura lentă
- Reconectare singleflight concurentă: reutilizează [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), iar mai multe corutine care declanșează simultan reconectarea după deconectare sunt fuzionate automat într-o singură stabilire de conexiune

## Specificația interfeței

### Strategii de parsare și selecție a nodurilor

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definirea și parsarea în masă a nodurilor peer, cu suport pentru IPv4, nume de domeniu și formatul `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Stabilirea conexiunilor cu hedging și managerul de conexiuni

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: setul de peer-uri și configurația de backoff și hedging
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: inițiază dialare secvențială sau concurentă cu hedging conform secvenței de selecție din `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, oferă metoda `message()`

## Testare locală cu containere

Configurația de containere din director poate fi folosită pentru a simula căderea nodurilor și comutarea în timp real; vezi [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
