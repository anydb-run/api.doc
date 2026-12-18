# peer

'n Universele hoëbeskikbaarheidsverblykingsbestuurbiblioteek vir meerder peer-nodusse, wat lasbalanseerstrategiekeuse, eksponensiële terugtrekkoeling en stroombreking, een-aksie-herverbondingsversmelting, kruislingshegging vir verblykingsopbou en idempotente, veilige foutoorskakeling bied.

Geskik vir scenario's met verskeie peer-PostgreSQL-, Valkey- of enige staatlose diens-nodusse; ontkoppel verblykingsbestuur van lees- en skryfveiligheidsbeleid: herverbonding en herprobing word slegs uitgevoer wanneer die aanroeper uitdruklik aandui dat die operasie idempotent is (`retry=true`) en die mislukking deur 'n afbreek op die oordraglaag veroorsaak is, om te voorkom dat skryfopdragte stilweg hergespeel word.

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigureer die lys peer-nodusse, die gladde geweegde rondloopstrategie en die kruislingsheggingsvertraging:

```moonbit
// Onleed peer-eindpunt-reekse (gebruik `default_port` wanneer geen poort uitdruklik aangedui word nie)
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

// Aktiveer slegs `retry=true` vir lees- of idempotente operasies, sodat herprobing na 'n afbreek na die volgende peer-eindpunt toegelaat word
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmes en werkverrigting

- Lasbalansering: `Order` ondersteun 'n vinnige roete wat sortering oorslaan wanneer gewigte gelyk is en geen nodusse afgekoel word nie; `RoundRobin` implementeer gladde geweegde rondloop en 'n konstante-snelheidsroete vir enkelnodusse, en versprei hoëgewigverkeer eweredig volgens prioriteitsvlakke; `Random` steekproef volgens kumulatiewe nie-nulgewigte
- Eksponensiële terugtrekkoeling: Peer-eindpunte wat herhaaldelik misluk, word vermy deur 'n koeltyd wat verdubbel; die maksimum word deur `max_cooldown_ms` beperk, en die koeltelling word ná 'n suksesvolle herverbonding gereset
- Kruislingshegging vir verblykingsopbou: Wanneer `hedge_ms` positief is en die hoofoproep die heggingsdrempel oorskry sonder om 'n verblyking te vestig, word die vooraf opgestarte alternatiewe nodus vroeg betrek om mee te ding om die verblyking; die eerste wat suksesvol is, neem die verblyking oor en kanselleer die stadige tak
- Gelyktydige een-aksie-herverbonding: Hergebruik [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); wanneer verskeie koroutines gelyktydig 'n afbreek en herverbonding aktiveer, word dit outomaties saamgevoeg tot 'n enkele verblykingsopbou

## Invoerbesonderhede

### Nodusontleding en keuringsbeleid

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Definieer en onleed peer-nodusse in grootmaat; ondersteun IPv4, domeinnaam en `[IPv6]:port`-formaat
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### Hedging van verbindingsopstelling en verbindingsbestuurder

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Peerversameling en terugval, hedging-konfigurasie
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Begin opeenvolgende of hedging-gelyktydige oproepe volgens die `PeerSet`-keusevolgorde
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, verskaf 'n `message()`-metode

## Plaaslike kontener-toetse

Gebruik die kontenerkonfigurasie in die gids om nodus-uitval en werklike oorgang te simuleer; sien [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
