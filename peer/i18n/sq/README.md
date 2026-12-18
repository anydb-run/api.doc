# peer

Librari e përgjithshme për menaxhimin e lidhjeve me disponueshmëri të lartë ndaj shumë peer-ëve, që ofron zgjedhje të strategjive të balancimit të ngarkesës, ndërprerje qarku me ftohje dhe pritje eksponenciale, bashkim të rilidhjeve single-flight, krijim lidhjesh me hedging dhe nisje të zhvendosura në kohë, si dhe failover të sigurt për operacionet idempotente

Përshtatet për skenarë me disa nyje PostgreSQL, Valkey ose nyje të çfarëdodolloji serveri pa gjendje, duke e shkëputur menaxhimin e lidhjeve nga politikat e sigurisë për lexim dhe shkrim: rilidhja dhe ripërpjekja kryhen vetëm kur thirrësi e shënon shprehimisht operacionin si idempotent (`retry=true`) dhe arsyeja e dështimit është ndërprerja në shtresën e transportit, duke shmangur riekzekutimin e heshtur të komandave të shkrimit.

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfiguroni listën e peer-ëve, strategjinë round-robin të ponderuar me zbutje dhe vonesën e hedging-it me nisje të zhvendosura në kohë:

```moonbit
// Analizon vargun e peer-it (kur porti nuk specifikohet shprehimisht, përdoret default_port)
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

// Aktivizoni retry=true vetëm për operacionet vetëm për lexim ose idempotente, për të lejuar kalimin te peer-i tjetër dhe ripërpjekjen pas ndërprerjes së lidhjes
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmet dhe performanca

- Balancimi i ngarkesës: `Order` mbështet një shteg të shpejtë që anashkalon renditjen kur peshat janë të barabarta dhe nuk ka nyje në ftohje; `RoundRobin` implementon round-robin të ponderuar me zbutje dhe një shteg të shpejtë me kohë konstante për një nyje të vetme, duke shpërndarë uniformisht trafikun me peshë të lartë sipas niveleve të prioritetit; `Random` bazohet në kampionimin kumulativ me peshë jozero
- Ftohja me pritje eksponenciale: peer-et me dështime të vazhdueshme shmangen për një kohë ftohjeje që dyfishohet progresivisht, me kufirin e sipërm të kufizuar nga `max_cooldown_ms`; numëruesi i ftohjes rivendoset pas një rilidhjeje të suksesshme
- Krijimi i lidhjeve me hedging dhe nisje të zhvendosura në kohë: kur `hedge_ms` është pozitive, nëse thirrja kryesore për lidhje e kalon pragun e hedging-it pa krijuar lidhje, nisin paraprakisht nyje rezervë që konkurrojnë për krijimin e lidhjes; dega që përfundon e para e merr lidhjen dhe dega e ngadaltë anulohet
- Rilidhje konkurrente single-flight: ripërdor [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) dhe, kur disa korutina shkaktojnë njëkohësisht rilidhje pas ndërprerjes, ato bashkohen automatikisht në të njëjtën përpjekje për krijimin e lidhjes

## Përshkrimi i ndërfaqes

### Analizimi i nyjeve dhe strategjitë e përzgjedhjes

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`: përcaktojnë dhe analizojnë në grup nyjet peer, me mbështetje për IPv4, emra domenesh dhe formatin `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Krijimi i lidhjeve me hedging dhe menaxheri i lidhjeve

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: bashkësi peer-ësh dhe konfigurime për backoff-in dhe hedging-un
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: nis thirrje sekuenciale ose konkurrente me hedging sipas sekuencës së përzgjedhur nga `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, ofron metodën `message()`

## Testim me kontejnerë lokalë

Mund të përdorni konfigurimin e kontejnerëve brenda direktorisë për të simuluar rrëzimin e nyjeve dhe kalimin në kohë reale; shihni [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
