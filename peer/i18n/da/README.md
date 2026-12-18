# peer

Et generisk bibliotek til højtilgængelig forbindelsesstyring for flere peer-noder, som tilbyder valg af belastningsfordelingsstrategi, eksponentiel backoff med nedkøling og sikring mod gentagelser, singleflight-sammenlægning af genforbindelser, vekslende hedge-oprettelse samt idempotent og sikker failover.

Velegnet til scenarier med flere peer PostgreSQL-, Valkey- eller andre stateless servernoder, hvor forbindelsesstyringen er frikoblet fra læse/skriv-sikkerhedsstrategier: Genforbindelse og gentagelse udføres kun, når den kaldende part eksplicit angiver, at operationen er idempotent (`retry=true`), og fejlårsagen er en afbrydelse på transportlaget, så skrivningskommandoer ikke gentages i stilhed.

## Brugseksempel

Indlæs i `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurer peer-liste, glat vægtet rundbordsstrategi og hedge-forsinkelser:

```moonbit
// Fortolk peer-strenge (brug default_port, hvis port ikke angives eksplicit)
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

// Aktiver retry=true kun for read-only- eller idempotente operationer, så forbindelsen efter afbrydelse kan skifte til næste peer-node og forsøges igen
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmer og ydeevne

- Belastningsfordeling: `Order` understøtter en hurtig sti, der springer sortering over, når alle noder har samme vægt og ingen afkøles; `RoundRobin` implementerer glat vægtet rundbord og en konstant hurtig sti for enkelte noder, hvor trafik med høj vægt fordeles jævnt efter prioriteringsniveau; `Random` baseres på kumulativ sampling af ikke-nul-vægte
- Eksponentiel backoff-nedkøling: Peer-noder med gentagne fejl undgås med en nedkølingstid, der fordobles, dog med en øvre grænse fastsat af `max_cooldown_ms`; nedkølingstælleren nulstilles efter en vellykket genforbindelse
- Vekslende hedge-oprettelse: Når `hedge_ms` er positiv, oprettes forbindingen til en standby-node forinden, hvis den primære opkaldsoperation stadig ikke har oprettet en forbindelse efter at have overskredet hedge-tærsklen; den første, der lykkes, overtager forbindelsen, og den langsomme gren annulleres
- Samtidig singleflight-genforbindelse: Genbruger [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), så når flere korutiner samtidig udløser en genforbindelse efter et brud, slås de automatisk sammen til én enkelt forbindelse

## Beskrivelse af grænsefladen

### Strategi for nodeopløsning og -valg

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Definerer og analyserer peer-noder i batch og understøtter IPv4, domænenavne samt formatet `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedge-forbindelser og forbindelsesadministrator

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Samling af peer-noder samt konfiguration for backoff og hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Initierer opkald i den rækkefølge, der vælges ud fra `PeerSet`, eller udfører hedge-opkald parallelt
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed` med metoden `message()`

## Test med lokale containere

Du kan bruge containerkonfigurationerne i mappen til at simulere nedbrud af noder og skift i realtid; se [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
