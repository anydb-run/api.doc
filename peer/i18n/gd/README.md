# peer

Leabharlann choitcheann airson stiùireadh ceanglaichean àrd-isearrachd eadar iomadh peering, a' toirt seachadan taghadh ro-innleachdan cothromachaidh luchd, fuarachadh le tilleadh easbhaidh easbonantail agus briseadh-cuairt, co-aonadh ath-cheangail aon-fhàis, togail ceanglaichean eadar-ghluasaid, agus gluasad-fàilligeadh sàbhailte le neart-dìreach.

Freagarrach airson suidheachaidhean le iomadh nòd PostgreSQL, Valkey no nòd frithealaiche gun staid sam bith, a' sgaradh stiùireadh ceanglaichean bho ro-innleachdan sàbhailteachd leughaidh-is-sgrìobhaidh: chan eilear a' dèanamh ath-cheangal no ath-dheuchainn ach nuair a chomharraicheas an neach-cuairteachaidh gu soilleir gu bheil an gnìomh neart-dìreach (`retry=true`) agus gur e briseadh san stèidh-tarraing a' chaid a' fàilligheadh, gus casg a chur air stiùireadh-sgrìobhaidh a bhith air ath-chur gu sàmhach.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Cuir air dòigh liosta nan nòdan peering, ro-innleachd cuairteachaidh còrdte le cuideam rèidh agus dàil eadar-ghluasaid:

```moonbit
// Sgrios stràigh peering (ma chaill port a chur an cèill gu soilleir, cleachd default_port)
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

// Cuir an gnìomh retry=true a-mhàin airson gnìomhan leugh-làimh no neart-dìreach, a' leigeil le gluasad chun nòd peering nas àirde às dèidh briseadh gus ath-dheuchainn
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritman agus coileanadh

- Cothromachadh luchd: tha `Order` a
- Fuachadh cùis-fhillte: a' seachnadh co-thorachan le teip leanmhainn le ùine fuachd a' dhol dà-phlaos gach tur, fo chrìoch `max_cooldown_ms`; ath-shuidhich cunntas fuachd nuair a bhios an ceangal ùr soirseach
- Sgaoilidh ceangal: nuair a tha `hedge_ms` dearbhach, ma bhriseas an prìomh-dhiail thairg an tasgadh sgaoilte gun ceangal fhathast, togair nòd cùltaig ro-làimh gus farpais airson ceangal; gabhaidh an tè a nì soirseachd an toiseach an ceangal agus cuiridh e dheth an t-sruth slaodach
- Co-ghabhaltach aon-tur: a' cur [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) an cèill, nuair a bhios iomadh co-phasg a' toiseachadh ceangal ùr aig an aon àm, thèid an aonadh gu fèin-ghnàthachadh gu aon cheangal

## Mìneachadh eadar-aghaidh

### Mìneachadh nòd is poileasaidh taghaidh

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: mìneachadh agus mìneachadh mòra co-thorachan, a' cur taic ri cruth IPv4, ainmean domhainn, agus `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Sgaoilidh ceangal is riaghaltair ceangail

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: suidheachadh co-thorachan agus cùis-fhillte, sgaoilidh
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: dìail a rèir raon taghaidh `PeerSet` gu bhith a' toiseachadh dìail sa chluibh no sgaoilte co-ghabhaltach
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, a' toirt seachad an modh `message()`

## Deuchainn soithich ionadail

Faodar suidheachadh soithich anns an fhacal a chleachdadh gus nòd a' dol sìos is atharrachadh beò a mhodal, faic [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
