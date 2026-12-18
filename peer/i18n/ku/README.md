# peer

Libreriyekî giştî yê baweriya bilind a rêveberiya girêdanê ji bo gelek peer, ku hilbijartina polîtikeyên barhevkirina barkê, sarbûna vegerandina eksponensiyel û valakirina devre, tevkûbûna nûvekirina girêdanê ya yekcarî, avakirina girêdana hevkariya têrê û veguherîna bextewer a îdempotent-a ewle pêşkêş dike

Ji bo senaryoyên ku gelek qalibên peer ên PostgreSQL, Valkey an jî qalibên xizmetkarê bê-hal hene, rêveberiya girêdanê ji polîtikeyên ewlehiya xwendinê û nivîsandinê veqetîne: tenê dema keraşer bi awayekî eşkere karîgerî wekî îdempotent nîşan bide (`retry=true`) û sedema şûstebûnê ji qatjimînê veqetiye be, nûvekirina girêdanê û hûrgelê tên kirin, da ku emrên nivîsandinê bi bêtevgerî neyên dubare kirin

## Mînakî bikaranînê

Di `moon.pkg` de tê xebitandin:

```moonbit
import {
  "anydb/api/peer",
}
```

Rêvebirina lîsteya peer'ên gelek, polîtikeya poll-ing-a bi qeweta wekhev û derengiya hevkariya têrê:

```moonbit
// Analîzkirina têkoka peer (dema ku port bi awayekî eşkere neyê diyar kirin, default_port tê bikaranîn)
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

// Tenê karîgeriyên xwendina tenê an jî îdempotent retry=true vedikin, da ku piştî qetişîna girêdanê veguherîna peer'ê jêrîn ji bo hûrgelê bê destûr
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorîtmayî û performansa

- Barhevkirina barkê: `Order` rêça bilez a derbaskirina rêzê dema qewet wekhev in û qalibên sar nebûn hene pêşkêş dike; `RoundRobin` poll-ing-a bi qeweta wekhev û rêça bilez ya sabît a qalibeke yekane pêk tîne, li gorî astên îstiqrarê herikîna bi qeweta bilind bi wekhevî belav dike; `Random` li ser nimûneya kumulative ya qewetên ne-sifir e
- Sarbûna vegerandina eksponensiyel: ji bo peer'ên ku bi rêzê şûstebûn dikin, dema sarbûnê bi zêdebûna du qat ve tê derbaskirin, sînor bi `max_cooldown_ms` ve tê sînorkirin, piştî serkeftina nûvekirina girêdanê hejmara sarbûnê tê vegerandin
- Avakirina girêdana hevkariya têrê: dema `hedge_ms` erênî be, dema ku hevkariya sereke dereng dibe û ji astê derbas dibe lê girêdanê hîn nehatî avakirin, qalibeke alîgir bi zû tê vekirin da ku di pêşbaziyê de girêdanê ava bike, yê ku pêşî serkeftinê distîne girêdanê digire û şaxa hêdî dikeve
- Nûvekirina girêdanê ya yekcarî ya heman-dem: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) tê dubare bikaranîn, dema ku gelek coroutine heman demê nûvekirina girêdana qetişîyayî derxînin, bi xweber wekî heman avakirina girêdanê tên tevkûbûn

## Ravekirina rêvekê

### Analîzkirin û polîtikeya hilbijartina qalibê

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`: pênasekirin û analîzkirina komî ya qalibên peer, piştgiriya IPv4, navê dinya û formatê `[IPv6]:port`
- `Balance`: `Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### Avakirina girêdana hevkariyê û rêveberê girêdanê

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: komê peer û rêvebirina vegerandin û hevkariyê
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: li gorî rêza hilbijartina `PeerSet`, hevkariya seriya an hevkariya heman-dem dike
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`: `InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`, rêbaza `message()` pêşkêş dike

## Tekaîka konteyner a herêmî

Rêvebirina konteyner a di navgûnê de dikare ji bo nîqaşkirina qetişîna qalib û veguherîna heman-dem were bikaranîn, bide ber [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
