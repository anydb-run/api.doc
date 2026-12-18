# peer

Eit generelt bibliotek for høgt tilgjengeleg tilkoplingsstyring for fleire likemantar, med val av lastbalanseringsstrategi, eksponentiell nedkjøling med sikring, singleflight-gjenknyting, vekselvis motverknad for tilkopling og idempotent-feilbyte.

Ett scenario med fleire likemant PostgreSQL-, Valkey- eller andre tilstandsfråe servernodar. Det skil tilkoplingsstyring frå strategiane for trygge lesingar og skrivingar: gjenknyting og nyforsøk utførast berre når kallaren uttrykkeleg markerer operasjonen som idempotent (`retry=true`) og feilen kjem av at transportlaget blir brote, slik at skrivekommandoar ikkje blir spelte opp att i det stille.

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurer ei liste over likemantar, ei glatt vektet rundrøystestrategi og forsinking for vekselvis motverknad:

```moonbit
// Fortolk likemantstrengar (bruk default_port dersom port ikkje er oppgjeven uttrykkeleg)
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

// Aktiver retry=true berre for berre-lesing eller idempotente operasjonar, slik at systemet kan byte til neste likemann og prøve på nytt etter eit sambandsbrot
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmar og yting

- Lastbalansering: `Order` støttar ein raskveg som skipar over sortering når nodane har lik vekt og ingen nedkjøling; `RoundRobin` implementerer jamna vekta rundspørjing og ein konstant raskveg for éin node, og fordelar trafikk med høg vekt jamt etter prioriteringsnivå; `Random` tek utval basert på kumulativ sampling av vekter som ikkje er null
- Nedkjøling med eksponentiell tilbakehald: Peerar med samanhengande feil unngår ved å doble nedkjølingstida, med ein øvre grense fastsett av `max_cooldown_ms`; etter vellukka gjenkopling nullstillast nedkjølingstellaren
- Veksla motkonstruksjon for sambandsoppretting: Når `hedge_ms` er positivt, startar hovudoppkallinga tidleg oppretting hos ein reserve node dersom sambandet framleis ikkje er oppretta etter motterskelen; den som først lukkast tek over sambandet og avbryt den langsamma greina
- Samtidig singleflight-gjenkopling: Gjenbrukar [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); når fleire korutinar samstundes utløyser gjenkopling etter sambandsbrot, slå dei automatisk saman til éin sambandsoppretting

## Grensesnittskildring

### Strategi for oppløysing og val av nodar

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Definerer og løyser opp peerar, òg i storleik; støttar IPv4, domenenamn og formatet `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Motkonstruksjon for sambandsoppretting og sambandshandsamar

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Samling av peerar og konfigurasjon for tilbakehald og motkonstruksjon
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Opprettar oppkallingar i den valde rekkjefølgja frå `PeerSet`, anten sekvensielt eller med samtidige motkonstruksjonsoppkallingar
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; tilbyr metoden `message()`

## Test med lokale containerar

Ein kan bruke containerkonfigurasjonane i mappa for å simulere at nodar går ned og skifte mellom dei i sanntid; sjå [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
