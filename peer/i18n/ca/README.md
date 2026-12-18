# peer

Biblioteca general de gestió de connexions d'alta disponibilitat per a múltiples equips, que ofereix selecció d'estratègies de balanceig de càrrega, retrocés exponencial amb refrigeració i disjuntor, fusió de reconexions solitàries, establiment de connexions mitjançant cobertura alternada i canvi de fallada segur i idempotent.

Adequada per a escenaris amb múltiples equips PostgreSQL, Valkey o qualsevol node de servidor sense estat, desacobla la gestió de connexions de les estratègies de seguretat de lectura i escriptura: només executa la reconexió i el reintent quan el cridador indica explícitament que l'operació és idempotent (`retry=true`) i la fallada es deu a una desconnexió de la capa de transport, evitant així la reexecució silenciosa d'instruccions d'escriptura.

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Configureu la llista d'equips, l'estratègia de rotació ponderada suau i el retard de cobertura alternada:

```moonbit
// Analitza les cadenes d'equips (si no s'especifica explícitament cap port, s'utilitza default_port)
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

// Activeu retry=true només per a operacions de només lectura o idempotents, per permetre canviar a l'equip següent i reintentar després d'una desconnexió
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmes i rendiment

- Balanceig de càrrega: `Order` admet una via ràpida que omet la classificació quan els pesos són iguals i no hi ha nodes en refrigeració; `RoundRobin` implementa una rotació ponderada suau i una via ràpida constant per a un sol node, distribuint uniformement el trànsit de gran pes segons el nivell de prioritat; `Random` es basa en el mostreig acumulatiu de pesos no nuls
- Retrocés exponencial amb refrigeració: evita els equips que fallen contínuament mitjançant temps de refrigeració que es dupliquen progressivament, amb un límit fixat per `max_cooldown_ms`; després d'una reconexió reeixida, es reinicia el recompte de refrigeració
- Establiment de connexions mitjançant cobertura alternada: quan `hedge_ms` és positiu, si la trucada principal no estableix la connexió abans d'assolir el llindar de cobertura, s'activa anticipadament un node de reserva per competir en l'establiment de la connexió; el primer que hi aconsegueix assumeix la connexió i cancel·la la branca lenta
- Reconexió solitària concurrent: reutilitza [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); quan diverses coroutines desencadenen simultàniament una reconexió per desconnexió, es fusionen automàticament en una única connexió

## Documentació de les interfícies

### Estratègies d'anàlisi i selecció de nodes

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: defineixen i analitzen en lot els equips, i admeten formats IPv4, noms de domini i `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Establiment de connexions mitjançant cobertura i gestor de connexions

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: conjunt d'equips i configuració de retrocés i cobertura
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: inicia trucades seqüencials o concurrents amb cobertura segons la seqüència seleccionada per `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, ofereix el mètode `message()`

## Proves de contenidors locals

Es pot utilitzar la configuració de contenidors del directori per simular la caiguda de nodes i la commutació en temps real; consulteu [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
