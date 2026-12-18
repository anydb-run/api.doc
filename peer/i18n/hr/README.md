# peer

Univerzalna biblioteka za upravljanje visokodostupnim vezama u okruženjima s više peer čvorova; nudi odabir strategija ravnomjerne opterećenosti, eksponencijalno odgađanje s hlađenjem i prekidačem, spajanje zasebnog ponovnog povezivanja, isprepleteno kompenzacijsko uspostavljanje veze te idempotentno i sigurno prebacivanje u slučaju kvara.

Primjenjivo u okruženjima s više peer čvorova PostgreSQLa, Valkeyja ili bilo kojeg stateless servera; razdvaja upravljanje vezama od strategija sigurnog čitanja i pisanja: ponovno povezivanje i pokušaj ponavljanja izvršavaju se samo kada pozivatelj izričito označi da je operacija idempotentna (`retry=true`) te kada je uzrok neuspjeha prekid transportnog sloja, čime se sprječava neprimijećeno ponavljanje naredbi za pisanje.

## Primjer uporabe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurirati popis peer čvorova, strategiju glatko ponderiranog kružnog redoslijeda i kašnjenje isprepletenog kompenzacijskog uspostavljanja:

```moonbit
// Parsiranje nizova peer čvorova (ako luka nije izričito navedena, upotrebljava se default_port)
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

// retry=true omogućiti samo za operacije čitanja ili idempotentne operacije, dopuštajući nakon prekida veze prebacivanje na sljedeći peer čvor i ponavljanje pokušaja
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmi i performanse

- Ravnomjerna opterećenost: `Order` podržava brzi put koji preskače sortiranje kada su težine jednake i nema čvorova u hlađenju; `RoundRobin` ostvaruje glatko ponderirani kružni redoslijed i konstantan brz put za pojedinačni čvor, ravnomjerno raspoređujući promet s visokom težinom prema prioritetnim razinama; `Random` temelji se na uzorkovanju prema kumulativnim težinama različitim od nule
- Eksponencijalno odgađanje s hlađenjem: peer čvorovima koji su uzastopno doživjeli neuspjeh izbjegava se pristup uz udvostručavanje vremena hlađenja, pri čemu je gornja granica ograničena parametrom `max_cooldown_ms`, a nakon uspješnog ponovnog povezivanja brojač hlađenja resetira se
- Isprepleteno kompenzacijsko uspostavljanje veze: kada je `hedge_ms` pozitivan, a glavno biranje broja nakon prekoračenja praga kompenzacije još nije uspostavilo vezu, unaprijed se pokreće rezervni čvor radi konkurentnog uspostavljanja veze; onaj koji prvi uspije preuzima vezu, a spori se ogranak otkazuje
- Konkurentno zasebno ponovno povezivanje: ponovna uporaba [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); kada više gorutina istodobno pokrene ponovno povezivanje nakon prekida veze, automatski se spajaju u jedno jedino uspostavljanje veze

## Opis sučelja

### Analiza i strategija odabira čvorova

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`: definira i masovno analizira parne čvorove; podržava IPv4, domene te format `[IPv6]:port`
- `Balance`: `Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedžirano uspostavljanje veza i upravitelj veza

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: skup parnih čvorova te konfiguracija backoffa i hedžiranja
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: u skladu s redoslijedom odabira `PeerSet`a pokreće uzastopno ili hedžirano paralelno bavljanje
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; nudi metodu `message()`

## Testiranje lokalnih kontejnera

Konfiguracijama kontejnera u navedenom direktoriju može se simulirati pad čvorova i prebacivanje u stvarnom vremenu; vidjeti [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
