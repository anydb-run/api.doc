# peer

Et generelt bibliotek for høytilgjengelighetsstyring av forbindelser mellom flere likeverdige endepunkter. Tilbyr valg av lastbalanseringsstrategier, eksponentiell nedkjøling med sikring, singleflight-samleslåing av gjenopprettinger, vekselvis motvirkende oppretting av forbindelser samt idempotent og sikker feiloverføring.

Egnet for miljøer med flere likeverdige PostgreSQL-, Valkey- eller andre tilstandsfraværende servernoder. Frikobler forbindelsesstyringen fra sikkerhetsstrategiene for lesing og skriving: Gjenoppretting og nytt forsøk utføres kun når kalleren uttrykkelig angir at operasjonen er idempotent (`retry=true`) og feilsårsaken er et brudd i transportlaget, slik at skrivebefalinger ikke gjentas i det stille.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurer listen over likeverdige endepunkter, jevnt vekta rundturingsstrategi og forsinkelse for vekselvis motvirkende oppretting:

```moonbit
// Fortolk endepunktsstrenger (bruk `default_port` dersom port ikke er angitt)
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

// Aktiver `retry=true` bare for bare-lesing eller idempotente operasjoner, slik at forbindelsen kan byttes til neste likeverdige endepunkt og forsøkes på nytt etter et brudd
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmer og ytelse

- Lastbalansering: `Order` støtter en hurtigvei som hopper over sortering når alle endepunkter har samme vekt og ingen er i nedkjøling; `RoundRobin` implementerer jevnt vekta rundturering og en konstant hurtigvei for en enkelt node, og fordeler tung trafikk jevnt etter prioriteringsnivå; `Random` baserer utvelgelsen på kumulativ sampling av vekter som ikke er null
- Eksponentiell nedkjøling: Likeverdige endepunkter som feiler flere ganger på rad unngås med en nedkjølingstid som dobles for hvert nytt feilforsøk, begrenset av `max_cooldown_ms`. Nedkjølings tellingen tilbakestilles etter vellykket gjenoppretting
- Vekselvis motvirkende oppretting av forbindelser: Når `hedge_ms` er positivt, starter en reservenode konkurransen om å opprette forbindelsen dersom hovedkallingen fortsatt ikke har fått opprettet forbindelsen når motvirkningstrerskelen er nådd. Den som lykkes først overtar forbindelsen og avbryter den langsomme forgreningen
- Samtidig singleflight-gjenoppretting: Gjenbruker [singleflight](https://github.com/anydb-run/api/tree/main/singleflight). Når flere korutiner samtidig utløser gjenoppretting etter et brudd, slås de automatisk sammen til én enkelt oppretting av forbindelsen

## Grensesnittsdokumentasjon

### Fortolkning av noder og valgstrategier

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Definerer og fortolker likeverdige noder enkeltvis og i partier, med støtte for IPv4, domenenavn og `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Motvirkende oppretting av forbindelser og forbindelsesbehandler

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Samling av likeverdige endepunkter samt konfigurasjon for nedkjøling og motvirkende oppretting
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Initierer sekvensiell eller motvirkende parallell oppringing i samsvar med valgregelosen i `PeerSet`
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，med metoden `message()`

## Lokale containertester

Du kan bruke containerkonfigurasjonene i katalogen til å simulere nodenedbrudd og sanntidsveksling，se [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)。
