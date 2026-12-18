# peer

Üldine kõrgsaadavusega ühendusehalduse teek mitme peeri jaoks, mis pakub tasakaalustamisstrateegiate valikut, eksponentsiaalset tagasitõmbumist ja jahutuskatkestust, üheharulise ühenduse taastamise ühendamist, vahelduvat vastuhakkamist ühenduse loomisel ning idempotentset ja turvalist tõrkevahetust.

Sobib olukordadele, kus on mitu PostgreSQL, Valkey või mis tahes olekuta serveri sõlme. Eraldab ühendusehalduse loe- ja kirjutamisturvalisuse strateegiatest: ühendust taastatakse ja uuesti proovitakse ainult siis, kui kutsuja märgib operatsiooni väljendlikult idempotendiks (`retry=true`) ning tõrke põhjuseks on transpordikihi katkemine, vältides seega kirjutamiskäskude vaikimisi korduvsaatmist.

## Kasutusnäide

Laadige sisse `moon.pkg` faili:

```moonbit
import {
  "anydb/api/peer",
}
```

Seadistage mitme peeri loend, sujuv kaalutud ringvalik ja vahelduva vastuhakkamise viivitus:

```moonbit
// Analüüsige peeri stringi (kui porti pole väljendlikult määratud, kasutatakse default_porti)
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

// Lülitage retry=true sisse ainult loe- või idempotentsete operatsioonide korral, et lubada pärast ühenduse katkemist järgmise peeri juurde ümber lülituda
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmid ja jõudlus

- Tasakaalustamine: `Order` toetab kiirteed, mis jättab sorteerimise vahele, kui kaalud on võrdsed ja jahutusrežiimis sõlmi pole; `RoundRobin` rakendab sujuvat kaalutud ringvalikut ja ühe sõlme konstantse kiirusteed, hajutades suure kaaluga liikluse ühtlaselt vastavalt prioriteeditasemetele; `Random` põhineb nullist erinevate kaalude kumulatiivsel valimisel
- Eksponentsiaalne tagasitõmbumine ja jahutamine: järjestikuste ebaõnnestumiste korral välditakse peeri kahekordistuva jahutusajaga, mille ülempiiri määrab `max_cooldown_ms`; pärast edukat ühenduse taastamist lähtestatakse jahutuse loendus
- Vahelduv vastuhakkamine ühenduse loomisel: kui `hedge_ms` on positiivne ja põhiline ühenduse loomine ei ole vastuhakkamisläve ületamise järel ikka veel õnnestunud, käivitatakse varasõlme ühenduse loomine konkureerimiseks; esimene edukas sõlm võtab ühenduse üle ja tühistab aeglasema haru
- Paralleelne üheharuline ühenduse taastamine: kasutatakse [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) teeki; kui mitu korutiini käivitavad korraga ühenduse katkemise tõttu taastamise, ühendatakse need automaatselt üheks ühenduse loomiseks

## Liidesed

### Sõlmede analüüsimine ja valikustrateegiad

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: määratlevad ja analüüsivad partii kaupa peer-sõlmi, toetades IPv4'i, domeeninimesid ning `[IPv6]:port` vormingut
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### V

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：peeride hulk ning backoff- ja hedgingu konfiguratsioon
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：kasutab `PeerSet`-i valimisteekonda ja algatab järjestikuse või hedgingu paralleelse ühenduse loomise
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，pakub meetodit `message()`

## Lokaalsete konteinerite testimine

Kaustas oleva konteinerikonfiguratsiooniga on võimalik simuleerida sõlme maha kõnnimist ja reaalajas üleminekut; vt [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
