# peer

Splošna knjižnica za upravljanje visoko razpoložljivih povezav med več vrstaki, ki ponuja izbiro strategij porazdelitve obremenitve, eksponentno zavlačevanje s hladilnim časom in preklopom varovalke, združevanje posamičnih ponovnih povezav, prepleteno kompenzacijsko vzpostavljanje povezav ter idempotentno varno preklopitev ob okvari.

Primerna za scenarije z več vrstaki PostgreSQL, Valkey ali poljubnimi brezstanjskimi strežniškimi vozlišči; loči upravljanje povezav od strategij varnega branja in pisanja: ponovno povezavo in ponovitev poskusa izvede le, če kličujoča stran izrecno označi, da je operacija idempotentna (`retry=true`), in je vzrok neuspeha prekinitev transportne plasti, s čimer se prepreči tiho ponovno izvajanje ukazov za pisanje.

## Primer uporabe

Uvoz v `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurirajte seznam vrstakov, strategijo gladkega ponderiranega krožnega izbiranja in zakasnitev prepletene kompenzacije:

```moonbit
// Razčleni niz vrstakov (če vrata niso izrecno določena, se uporabi default_port)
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

// retry=true vklopite le za operacije samo za branje ali idempotentne operacije; po prekinitvi je dovoljen preklop na naslednjega vrstaka in ponovitev poskusa
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmi in zmogljivost

- Porazdelitev obremenitve: `Order` podpira hitro pot, ki preskoči razvrščanje, kadar so teže enake in ni hladilnih vozlišč; `RoundRobin` izvaja gladko ponderirano krožno izbiranje in konstantno hitro pot za enojno vozlišče ter enakomerno porazdeli promet z visoko težo po prioritetnih ravneh; `Random` temelji na vzorčenju na podlagi neničelne kumulativne teže
- Eksponentno zavlačevanje s hladilnim časom: za vrstake z zaporednimi neuspehi se uporabi hladilni čas, ki se podaljšuje z dvakratnikom, pri čemer zgornjo mejo določa `max_cooldown_ms`; po uspešni ponovni povezavi se število hladilnih ciklov ponastavi
- Prepleteno kompenzacijsko vzpostavljanje povezav: kadar je `hedge_ms` pozitiven in glavni klic čez prag kompenzacije še ni vzpostavil povezave, se predčasno sproži rezervno vozlišče za tekmovalno vzpostavljanje; prvo uspešno vozlišče prevzame povezavo in prekine počasno vejo
- Vzporedna posamična ponovna povezava: ponovna uporaba [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); ko več gorutin hkrati sproži ponovno povezavo po prekinitvi, se samodejno združijo v eno samo vzpostavljanje povezave

## Opis vmesnikov

### Razčlenjevanje vozlišč in strategije izbire

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: opredeljujejo in množično razčlenjujejo vrstake; podpirajo formate IPv4, domenskih imen in `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Kompenzacijsko vzpostavljanje povezav in upravljalnik povezav

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: zbirka vrstakov ter konfiguracija zavlačevanja in kompenzacije
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: v skladu s selekcijo `PeerSet` sproži zaporedno ali vzporedno kompenzacijsko klicanje
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; zagotavlja metodo `message()`

## Lokalno testiranje v vsebnikih

V mapi lahko uporabite konfiguracije vsebnikov za simulacijo izpada vozlišč in preklopov v realnem času; glejte [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
