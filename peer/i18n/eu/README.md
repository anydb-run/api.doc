# peer

Peer anitzetarako diseinatutako konexioak kudeatzeko liburutegi erabilgarritasun handiko orokor bat; karga-reparteko estrategia aukeraketa, atzerapen esponentzialeko hozte-mekanismoa, berrizkonektazio bakarreko batuketa, konexioak txandakatuz orekatzea eta akats-aldaketa idempotente eta segurua eskaintzen ditu.

Peer anitzeko PostgreSQL, Valkey edo egoerarik gabeko zerbitzari-nodoak dituzten giroetarako egokia da; konexio-kudeaketa eta irakurketa-idazketa segurtasuneko estrategiak bereizten ditu: dei-egileak espliziki adierazten duen operazioa idempotentea denean (`retry=true`) eta hutsaren arrazoia garraio-geruzako deskonexioa denean bakarrik berrizkonektatu eta berriro saiatzen da, idazteko aginduak isilean berrabiaraztea saihesteko.

## Erabilera-adibidea

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigura peer-multzoen zerrenda, ziklo-ordaindu arintzeko estrategia eta orekatzeko atzerapen txandakatua:

```moonbit
// Deskonpondu peer-en kateak (portua esplizituki adierazi ezean, default_port erabiltzen da)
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

// `retry=true` bakarrik aktibatu irakurketa-bakarrikako edo idempotentzia duten operazioetarako; deskonektatu ondoren hurrengo peer-era aldatzea eta berriro saiatzea onartzen du
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmoak eta errendimendua

- Karga-repartea: `Order`-ek pisu berdineko eta hozte-aldirik gabeko nodoen kasuan ordenatzea saltzeko bide azkarra eskaintzen du; `RoundRobin`-ek ziklo-ordaindu arintzea eta nodo bakarreko bide konstante eta azkarra gauzatzen ditu, lehentasun-mailaren arabera pisu handiko trafikoa modu uniformean banatuz; `Random`-ek pisu ez-zeroen metaketan oinarritutako laginketa erabiltzen du
- Atzerapen esponentzialeko hoztea: huts egiten jarraitzen duten peer-ek hozte-denbora bikoitzen da, muga maximoa `max_cooldown_ms`-ek ezartzen duena, eta berrizkonektatzeak arrakasta izan ondoren kontagailua berrezarri egiten da
- Konexioak txandakatuz orekatzea: `hedge_ms` balio positiboa bada, deialdi nagasiak orekatzeko atalasea gainditu arren konexiorik lortu ez badu, aurretik abiarazten du nodo erreserbatua konexioan lehiatzeko; lehenengo arrakastatzen denak konexioa bereganatzen du eta adar motela deuseztatzen du
- Berrizkonektazio bakarra aldi berean: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) berrerabiltzen du; hainbat korutinak aldi berean deskonexioaren ondorengo berrizkonektazioa abiarazten badute, automatikoki konexio-berreraikuntza bakarrera batzen

## Interfazearen azalpena

### Nodoen analisi sintaktikoa eta hautaketa-estrategia

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: pareko nodoak definitzen eta multzoka analisatzen dituzte; IPv4, domeinu-izenak eta `[IPv6]:port` formatua onartzen dituzte
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedging bidezko konexio-ezarpena eta konexio-kudeatzailea

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: parekoen multzoa eta atzerapen- eta hedging-konfigurazioa
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet`-en hautaketa-sekuentziaren arabera, konexio-deiak sekuentzialki edo hedging bidez konkurrenteki hasten ditu
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; `message()` metodoa eskaintzen du

## Tokiko edukiontzi-probak

Direktorioan dagoen edukiontzi-konfigurazioa erabil daiteke nodoen matxurak eta denbora errealeko trukaketa simulatzeko; ikus [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
