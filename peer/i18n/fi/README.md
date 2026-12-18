# peer

Monen vertaispään yleinen korkean käytettävyyden yhteyshallintakirjasto, joka tarjoaa kuormantasausstrategioiden valinnan, eksponentiaalisen taantuman, jäähdytyksen ja sulakkeen, yhden lennon uudelleenliittymisen yhdistämisen, vuorottelevan suojayhteydenmuodostuksen sekä idempotenttisen turvallisen vikasiirron.

Sopii tilanteisiin, joissa on useita vertais-PostgreSQL-, Valkey- tai muita tilattomia palvelinsolmuja; se irrottaa yhteyshallinnan luku- ja kirjoitusturvallisuusstrategioista: uudelleenliittymistä ja uudelleenyritystä tehdään vain, kun kutsuja ilmoittaa nimenomaisesti operaation idempotentiksi (`retry=true`) ja virheen syy on siirtokerroksen katkeaminen, jolloin vältetään kirjoituskomentojen hiljainen toistaminen.

## Käyttöesimerkki

Tuodaan `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/peer",
}
```

Määritetään usean vertaispään luettelo, tasapainotettu painotettu pyörövalintastrategia ja vuorottelevan suojayhteydenmuodostuksen viive:

```moonbit
// Jäsennetään vertaispää merkkijonona (käytetään oletusporttia, jos porttia ei ole määritetty nimenomaisesti)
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

// Aktivoidaan retry=true vain vain luku- tai idempotenttisille operaatioille, jolloin yhteyden katkeamisen jälkeen voidaan vaihtaa seuraavaan vertaispäähän ja yrittää uudelleen
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmit ja suorituskyky

- Kuormantasaus: `Order` tukee nopeaa polkua, joka ohittaa lajittelun, kun painot ovat yhtä suuria eikä jäähdytettäviä solmuja ole; `RoundRobin` toteuttaa tasapainotetun painotetun pyörövalinnan ja yhden solmun vakioaikaisen nopean polun sekä jakaa suuren painon liikenteen tasaisesti etusijatasojen mukaan; `Random` perustuu nollasta poikkeavien painojen kumulatiiviseen otantaan
- Eksponentiaalinen taantuma ja jäähdytys: peräkkäin epäonnistuneita vertaispäitä vältetään kaksinkertaistuvan jäähdytysajan mukaisesti, ylärajaa rajoittaa `max_cooldown_ms`, ja onnistuneen uudelleenliittymisen jälkeen jäähdytyslaskuri nollataan
- Vuorotteleva suojayhteydenmuodostus: kun `hedge_ms` on positiivinen ja pääsoitto ylittää suojakynnyksen eikä yhteyttä ole vielä muodostettu, varasolmu käynnistetään etuajassa kilpailemaan yhteyden muodostamisesta; ensimmäisenä onnistunut ottaa yhteyden haltuunsa ja peruu hitaan haaran
- Samanaikainen yhden lennon uudelleenliittyminen: käytetään uudelleen [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) -toteutusta; kun useat korutiinit käynnistävät yhteyden katkeamisen jälkeisen uudelleenliittymisen samanaikaisesti, ne yhdistetään automaattisesti yhdeksi yhteydenmuodostukseksi

## Rajapintakuvaus

### Solmujen jäsentäminen ja valintastrategia

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)` ja `Peer::parse_many(raws, default_port~, weight?, priority?)`: määrittelevät ja jäsentävät vertaissolmut erissä; tukevat IPv4-, verkkotunnus- ja `[IPv6]:port`-muotoja
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedging-yhteydenmuodostus ja yhteyshallinta

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: vertaisjoukko sekä backoff- ja hedging-asetukset
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: aloittaa `PeerSet`in valintasekvenssin mukaisen peräkkäisen tai hedging-rinnakkaisen yhteydenmuodostuksen
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; tarjoaa `message()`-menetelmän

## Paikallinen konttitestaus

Hakemiston konttiasetuksilla voidaan simuloida solmun kaatumista ja reaaliaikaista vaihtoa, katso [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
