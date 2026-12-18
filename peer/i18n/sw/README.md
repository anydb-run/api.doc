# peer

Maktaba ya jumla ya usimamizi wa viungo yenye upatikanaji wa juu, inayolenga mihendeleo mingi ya peer, inayotoa uchaguzi wa mikakati ya usambazaji wa mzigo, kurejea kwa kasi kwa kuzidisha mara

Inafaa katika hali ya kuwa na nodi nyingi za peer za PostgreSQL, Valkey au seva yoyote isiyohifadhi hali, ikitenganisha usimamizi wa muunganisho na sera za usalama wa kusoma na kuandika: kuunganisha upya na kujaribu tena hufanyika tu wakati mwombaji anapoeleza wazi kuwa operesheni ni idempotent (`retry=true`) na sababu ya kushindwa ni kukatika kwa tabaka la usafirishaji, ili kuepuka amri za uandishi kurudiwa kimya kimya.

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Sanidi orodha ya peer nyingi, mkakati wa mzunguko laini wa uzani na ucheleweshaji wa kuzuia kwa njia ya kuingiliana:

```moonbit
// Tafsiri mfuatano wa peer (tumia default_port wakati bandari haijabainishwa wazi)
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

// Washa retry=true tu kwa operesheni za kusoma tu au idempotent, kuruhusu kubadilika hadi peer inayofuata na kujaribu tena baada ya kukatika
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritimu na utendaji

- Usawazishaji wa mzigo: `Order` inasaidia njia ya haraka ya kuruka upangaji wakati uzani ni sawa na hakuna nodi zilizo katika kipindi cha kupumzika; `RoundRobin` hutekeleza mzunguko laini wa uzani na njia ya haraka ya thamani isiyobadilika kwa nodi moja, ikisambaza kwa usawa trafiki yenye uzani mkubwa kulingana na viwango vya kipaumbele; `Random` hutumia sampuli ya mkusanyiko wa uzani usio sifuri
- Kupumzika kwa kurudi nyuma kwa kasi ya kielelezo: Peer zinazoshindwa mfululizo huepukwa kwa muda wa kupumzika unaoongezeka maradufu, ukomo ukiwa chini ya `max_cooldown_ms`, na hesabu ya kupumzika hurekebishwa baada ya kuunganisha upya kufanikiwa
- Kuunganisha kwa kuzuia kwa njia ya kuingiliana: Wakati `hedge_ms` ni chanya, kama upigaji simu mkuu unazidi kizingiti cha kuzuia bila kuunganisha, nodi mbadala huanzishwa mapema kushindania kuunganisha, na anayefanikiwa kwanza huchukua muunganisho na kughairi tawi la polepole
- Kuunganisha upya kwa pamoja kwa singleflight: Kutumia tena [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), wakati goroutine nyingi zinapoanzisha kuunganisha upya baada ya kukatika kwa wakati mmoja huunganishwa kiotomatiki kuwa kuunganisha moja

## Maelezo ya kiolesura

### Utatuzi wa nodi na mkakati wa uchaguzi

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Hufafanua na kutatua kwa wingi nodi za peer, zikisaidia miundo ya IPv4, majina ya kikoa na `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Kuunganisha kwa kuzuia na kidhibiti cha muunganisho

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Mkusanyiko wa peer na usanidi wa kurudi nyuma na kuzuia
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Huanzisha upigaji simu kwa mfuatano au kwa kuzuia kwa wakati mmoja kulingana na mfuatano wa uchaguzi wa `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, hutoa mbinu ya `message()`

## Majaribio ya kontena ya ndani

Unaweza kutumia usanidi wa kontena ulio ndani ya saraka kuiga kushindwa kwa nodi na kubadilishana kwa wakati halisi, tazama [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
