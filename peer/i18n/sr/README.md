# peer

Univerzalna biblioteka za upravljanje visokorazpoloživim vezama između više pira, koja nudi izbor strategija balansiranja opterećenja, eksponencijalno odlažanje sa zaštitom od preopterećenja, singleflight spajanje ponovnih povezivanja, prepleteno hedžovano povezivanje, kao i failover koji poštuje idempotentnost.

Primena u scenarioima sa više peer PostgreSQL, Valkey ili proizvoljnih bezdržavnih serverskih čvorova, razdvajanje upravljanja vezama od sigurnosnih strategija čitanja i pisanja: ponovno povezivanje i ponovni pokušaji izvršavaju se samo kada pozivač izričito označi da je operacija idempotentna (`retry=true`) i kada je uzrok neuspeha prekide na transportnom sloju, sprečavajući tiho ponovno slanje komandi za pisanje.

## Primer upotrebe

Uvesti u `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurisati listu pira, strategiju glatkog ponderisanog kružnog izbornika i kašnjenje za prepleteno hedžovanje:

```moonbit
// Rešavanje niza za pira (kada port nije izričito naveden, koristi se default_port)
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

// retry=true omogući samo za read-only ili idempotentne operacije, dozvoljavajući prebacivanje na sledećeg pira nakon prekida za ponovni pokušaj
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmi i performanse

- Balansiranje opterećenja: `Order` podržava brzi put bez sortiranja kada su težine jednake i nema čvorova u hlađenju; `RoundRobin` implementira glatko ponderisano kružno izborniko i konstantni brzi put za pojedinačni čvor, ravnomerno raspoređujući saobraćaj visoke težine po nivoima prioriteta; `Random` vrši uzorkovanje na osnovu kumulativnih težina različitih od nule
- Eksponencijalno odlažanje: za uzastopno neuspešne pira, vreme hlađenja raste udvostručenjem, sa gornjom granicom `max_cooldown_ms`; nakon uspešnog ponovnog povezivanja brojač hlađenja se resetuje
- Prepleteno hedžovano povezivanje: kada je `hedge_ms` pozitivan, ako glavni poziv na povezivanje ne uspostavi vezu pre prelaska praga hedžovanja, rezervi čvor se unapred pokreće za takmičenje u uspostavljanju veze; onaj koji prvi uspeje preuzima vezu i otkazuje sporiju granu
- Konkurentno singleflight ponovno povezivanje: koristi [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), tako da se kada više koreuta istovremeno pokrene ponovno povezivanje zbog prekida, oni automatski spajaju u jednu operaciju povezivanja

## Opis interfejsa

### Rešavanje čvorova i strategije izbora

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: definisanje i masovno rešavanje peer čvorova, sa podrškom za IPv4, domenske adrese i format `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedžovano povezivanje i menadžer veza

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: skup pira i konfiguracija odlašanja i hedžovanja
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: pokreće sekvencijalno ili hedžovano konkurentno povezivanje prema nizu izbora `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, sa metodom `message()`

## Lokalno testiranje u kontejnerima

Konfiguracije kontejnera u direktorijumu mogu se koristiti za simulaciju padova čvorova i prebacivanja u realnom vremenu, v. [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
