# peer

Ett generiskt bibliotek för hantering av hög tillgängliga anslutningar mellan flera peer-noder, med val av lastbalanseringsstrategier, exponentiell backoff med cooldown och strömbrytarfunktion, single-flight-sammanslagning vid återanslutning, korsvis hedge-anslutning samt idempotent och säker failover.

Avsett för scenarier med flera peer-noder av PostgreSQL, Valkey eller valfria stateless servernoder. Kopplar loss anslutningshanteringen från strategier för säker läs- och skrivåtkomst: återanslutning och omförsök utförs endast när anroparen uttryckligen markerar operationen som idempotent (`retry=true`) och felet beror på en nedbruten transportanslutning, för att förhindra att skrivkommandon spelas upp tyst.

## Användarexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurera en lista över peer-noder, en strategi för jämnt viktad round-robin samt en fördröjning för korsvis hedge:

```moonbit
// Parsa peer-strängar (använd default_port om ingen port anges explicit)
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

// Aktivera retry=true endast för läs- eller idempotenta operationer, så att systemet kan byta till nästa peer och försöka igen efter en bruten anslutning
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmer och prestanda

- Lastbalansering: `Order` stöder en snabb väg som hoppar över sortering när alla noder har samma vikt och ingen cooldown pågår; `RoundRobin` implementerar jämnt viktad round-robin samt en konstant snabb väg för enskilda noder, och fördelar hög trafik jämnt enligt prioriteringsnivåer; `Random` baseras på ackumulerad sampling av nollskilda vikter
- Exponentiell backoff med cooldown: Peer-noder som misslyckats upprepade gånger undviks med en cooldown-tid som fördubblas för varje misslyckande, upp till en övre gräns bestämd av `max_cooldown_ms`. Efter en lyckad återanslutning återställs cooldown-räkningen
- Korsvis hedge-anslutning: När `hedge_ms` är ett positivt värde och den primära anslutningsförsökningen inte lyckats inom hedge-tröskeln, startas en reservnod i förväg för att konkurrera om anslutningen. Den som lyckas först tar över anslutningen och avbryter den långsammare grenen
- Samtidig single-flight-återanslutning: Återanvänder [singleflight](https://github.com/anydb-run/api/tree/main/singleflight). När flera korutiner samtidigt utlöser återanslutning efter en nedbruten anslutning slås de automatiskt samman till ett enda anslutningsförsök

## Gränssnittsbeskrivning

### Nodparsning och valstrategier

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Definierar och parsar peer-noder, enskilt eller i batch, och stöder IPv4, domännamn samt `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedge-anslutning och anslutningshanterare

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: En samling peer-noder samt konfigurationer för backoff och hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：Initiera anrop i sekvens eller som hedge med parallella anrop enligt `PeerSet`-urval
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，med metoden `message()`

## Lokala container-tester

Använd containerkonfigurationerna i katalogen för att simulera nodnedbrott och failover i realtid, se [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
