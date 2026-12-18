# peer

Algemene hoogbeschikbare verbindingsbeheerbibliotheek voor meerdere peers, met ondersteuning voor loadbalancingstrategie-selectie, exponentiële backoff-koeling met circuit breaking, single-flight herverbindingssamenvoeging, interleaved hedged connecties en idempotent-veilige failover.

Geschikt voor scenario's met meerdere peer PostgreSQL-, Valkey- of willekeurige stateless servernodes, waarbij het verbindingsbeheer is ontkoppeld van lees-/schrijfveiligheidsstrategieën: herverbinding en retry worden alleen uitgevoerd wanneer de aanroeper de operatie expliciet als idempotent aanduidt (`retry=true`) én de oorzaak van het falen een transportlaag-onderbreking is, om stilzwijgend herhalen van schrijfopdrachten te voorkomen.

## Gebruiksvoorbeeld

In `moon.pkg` importeren:

```moonbit
import {
  "anydb/api/peer",
}
```

Configureer de peerlijst, de smooth weighted round-robin-strategie en de interleaved hedge-vertraging:

```moonbit
// Parseer peer-strings (gebruik default_port wanneer geen poort expliciet is opgegeven)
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

// Schakel retry=true alleen in voor read-only- of idempotente operaties, zodat na een onderbreking kan worden overgeschakeld naar de volgende peer voor een nieuwe poging
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmen en prestaties

- Loadbalancing: `Order` ondersteunt een snelle pad om sortering over te slaan wanneer alle nodes gelijk gewogen zijn en er geen gekoelde nodes zijn; `RoundRobin` implementeert smooth weighted round-robin en een constant-snel pad voor individuele nodes, waarbij zwaar gewogen verkeer gelijkmatig over prioriteitsniveaus wordt verdeeld; `Random` gebruikt cumulatieve sampling van niet-nul gewichten
- Exponentiële backoff-koeling: voor peers die herhaaldelijk falen wordt een dubbelwordende koelperiode toegepast, begrensd door `max_cooldown_ms`; na een succesvolle herverbinding wordt de koelteller gereset
- Interleaved hedged connecties: wanneer `hedge_ms` positief is en de primaire dial de hedge-drempel overschrijdt zonder verbinding, worden reserve-nodes vroegtijdig opgestart om te concurreren; de node die als eerste slaagt neemt de verbinding over en annuleert de langzamere tak
- Concurrente single-flight herverbinding: maakt gebruik van [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); wanneer meerdere coroutines tegelijk een herverbinding na onderbreking triggeren, worden deze automatisch samengevoegd tot één enkele connectie

## Interfacebeschrijving

### Noderesolutie en selectiestrategieën

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definiëren en batch-parsen peer-nodes, met ondersteuning voor IPv4, domeinnamen en `[IPv6]:port`-formaat
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedged connecties en verbindingsmanager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: peer-verzameling en backoff-/hedge-configuratie
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: initieert sequentiële of hedged concurrente dials op basis van de selectievolgorde van `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, biedt de `message()`-methode

## Lokale container-test

U kunt de containerconfiguratie in de map gebruiken om node-storingen en realtime-overeschakelingen te simuleren, zie [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
