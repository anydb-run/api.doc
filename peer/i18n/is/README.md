# peer

Almennur tengistýrslukallskjal með hári þjónustufærni fyrir fjölmarga jafningjaþræla, sem veitir val á álagsjafnunarstefnum, veldislega afturköllun með kólnun og brotstýringu, sameiningu einra endurtenginga, víxlaða mótvægisupptöku við tengingarmyndun og valdbeitingaröryggisbundna villuskiptingu.

Hentar aðstæðum með fleiri jafningja PostgreSQL, Valkey eða hvaða ástandsleysandi þjónahnúta sem er, og aðskilur tengistýringu frá stefnum um öryggi lestrar og skrifta: endurtenging og endurtilraun fara aðeins fram þegar kallandinn tilgreinir skýrt að aðgerðin sé idempotent (`retry=true`) og bilunin stafar af rofi á flutningslögnum, til að koma í veg fyrir að skriftarfyrirmæli séu endurleikin hljóðlega.

## Notkunardæmi

Innleiðið í `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Stillið lista yfir marga jafningja, slétta vægi miðað við lotu og víxlhliðað mótvægistaf:

```moonbit
// Greinið strengi jafningja (notið default_port þegar port hefur ekki verið tilgreint skýrt)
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

// Virkið aðeins retry=true fyrir lestrar- eða idempotent aðgerðir, svo hægt sé að skipta yfir á næsta jafningja og reyna aftur eftir tengingarbilun
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Reiknirit og afkastagetu

- Álagsjafnun: `Order` styður hraðbraut sem sleppur sortun þegar vægi eru jöfn og engir hnútar eru í kælingu; `RoundRobin` útfærir slétta vægi miðað við lotu og fasta hraðbraut fyrir einan hnút, og dreifir umferð með miklu vægi jafnt eftir forgangsstigum; `Random` byggist á sýnatöku út frá samanlögðum vægum sem eru ekki núll
- Veldisvísisbundið kælingartímabil: Fyrir jafningja sem bregðast samfleytt er beitt auknu kælingartíma sem tvöfaldast, en hámarkið er takmarkað af `max_cooldown_ms`; eftir heppna endurtengingu er kælingartalningin endurstillt
- Víxlhliðað mótvægistengingaruppbygging: Þegar `hedge_ms` er jákvætt og aðalupphringing nær ekki að koma tengingu á eftir að hafa farið yfir mótvægismörkin eru varahnútar kallaðir fram fyrirfram til að keppa um tenginguna; sá sem tekst fyrst tekur við tengingunni og hægförnu greininni er aflýst
- Samhliða eindregin endurtenging: Endurnýtað er [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); þegar fleiri samþræðir kalla fram endurtengingu vegna tengingarbilunar á sama tíma eru beiðnirnar sameinaðar sjálfkrafa í eina tengingaruppbyggingu

## Skýringar á viðmótum

### Greining hnúta og valstrategía

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：Skilgreinir og greinir jafnanda í hóp, með stuðningi við IPv4, leitanöfn og `[IPv6]:port` snið
- „Jafn“：„Röð“、„Slembi“、„Röðbundið skipti“
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### Hliðstæð tengingar og tengistýring

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：Safn jafningja og stillingar fyrir biðtíma og hliðstæða tengingu
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：Byrjar röð eða hliðstæðar samtímis símtölur samkvæmt vali úr `PeerSet`
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，veitir `message()` aðferð

## Prófanir með staðbundnum ílátum

Nota má ílátastillingarnar í möppunni til að líkja eftir því að hnútar hrynji og skipta um hnút í rauntíma, sjá [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
