# peer

Több peer-csomóponthoz készült általános, magas rendelkezésre állású kapcsolatkezelő könyvtár, amely terheléselosztási stratégia-kiválasztást, exponenciális visszaküldéses hűtéssel biztosítékkioldást, singleflight újracsatlakozási összevonást, egymásba csúsztatott ellensúlyozó kapcsolatteremtést és idempotens, biztonságos hibalátást kínál.

Ilyen környezetekre alkalmas, ahol több, egymással peer-kapcsolatban álló PostgreSQL-, Valkey- vagy bármely állapotmentes szervercsomópont található; a kapcsolatkezelést és az olvasási-írási biztonsági stratégiákat szétválasztja: újracsatlakozást és újrapróbálkozást csak akkor hajt végre, ha a hívó fél kifejezetten idempotensnek jelöli az operációt (`retry=true`), és a hiba oka a szállítási réteg megszakadása, így elkerülhető az írási utasítások csendes ismételt leadása.

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/peer",
}
```

Többpontos lista, simított súlyozott körkörös terheléselosztási stratégia és egymásba csúsztatott ellensúlyozási késleltetés beállítása:

```moonbit
// Peer-csomópont-karakterláncok elemzése (kifejezetten megadott port hiányában a default_port használata)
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

// A retry=true csak olvasási vagy idempotens műveleteknél engedélyezhető; így megszakadás esetén a következő peer-csomópontra váltva újrapróbálkozhat
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmusok és teljesítmény

- Terheléselosztás: az `Order` azonos súlyú, hűtés-állapot nélküli csomópontok esetén gyorsútvonallal elkerüli a rendezést; a `RoundRobin` simított súlyozott körkörös terheléselosztást és egyetlen csomópontra vonatkozó konstans gyorsútvonalat valósít meg, a magas súlyú forgalmat prioritási szint szerint egyenletesen szétosztva; a `Random` nem nulla súlyok kumulatív mintavételezésén alapul
- Exponenciális visszaküldéses hűtés: a sorozatosan sikertelen peer-csomópontok esetén a hűtési időt kétszeresével növeli, a felső korlátot a `max_cooldown_ms` határozza meg; a sikeres újracsatlakozás után a hűtési számláló nullázódik
- Egymásba csúsztatott ellensúlyozó kapcsolatteremtés: ha a `hedge_ms` pozitív, és a fő hívás az ellensúlyozási küszöböt meghaladva sem hoz létre kapcsolatot, a tartalék csomópontok korábban megkezdik a kapcsolatteremtési versenyt; az elsőként sikeres csomópont átveszi a kapcsolatot, a lassabb ágat pedig megszakítja
- Egyidejű singleflight újracsatlakozás: a [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) újrahasznosításával, ha több goroutine egyszerre indít megszakadt kapcsolat újracsatlakozását, ezek automatikusan egyetlen kapcsolatteremtési műveletté egyesülnek

## Interfés leírás

### Csomópont-elemzés és kiválasztási stratégia

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: peer-csomópontok definiálása és tömeges elemzése; támogatja az IPv4-címeket, a domainneveket és az `[IPv6]:port` formátumot
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Ellensúlyozó kapcsolatteremtés és kapcsolatkezelő

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: peer-csomópontok gyűjteménye, valamint a visszaküldéses hűtés és az ellensúlyozás beállítása
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: a `PeerSet` által kiválasztott sorrendben vagy ellensúlyozó, egyidejű hívásokkal indítja el a kapcsolatteremtést
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; rendelkezésre áll a `message()` metódus

## Helyi konténeres tesztelés

A könyvtárban található konténerkonfigurációk segítségével szimulálhatók a csomópontok leállása és a valós idejű váltás; lásd: [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
