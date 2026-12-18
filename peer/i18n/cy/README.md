# peer

Llyfrgell gyffredinol rheoli cysylltiadau ag uchel dderbyniadwy ar gyfer nifer o bartneriaid, sy'n darparu dewis strategaethau cydbwyso llwyth, oeri a thori cylch â thynnu'n ôl esbonyddol, uno ailgysylltiadau unigol, sefydlu cysylltiadau trywyddol a throi drosodd yn ddiogel ac yn ymddidderfynol.

Yn addas ar gyfer senarios sy'n cynnig nifer o nodau PostgreSQL, Valkey neu unrhyw nodau gweinydd heb gadw cyflwr fel partneriaid, gan wahanu rheoli cysylltiadau oddi wrth strategaethau diogelwch darllen a ysgrifennu: dim ond pan nodir yn benodol gan y galwyr fod y gweithrediad yn ymddidderfynol (`retry=true`) a bod rheswm y fethiant yn datgysylltu haen drosglwyddo y caiff ailgysylltu ac ailgeisio eu gwneud, gan atal gorchmynion ysgrifennu rhag cael eu hailchwarae'n dawel.

## Enghraifft defnydd

Mewnbynnwch yn `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Gosodwch restr bartneriaid, strategaeth cylchdroi â phwysoli llyfn a oedi trywyddol:

```moonbit
// Dadansoddi crynodion partner (defnyddir default_port os nad porth wedi'i nodi'n benodol)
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

// Dim ond ar gyfer gweithrediadau darllen yn unig neu ymddidderfynol y gosodir retry=true, gan ganiatáu newid i'r partner nesaf ar ôl datgysylltu
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorithmau a pherfformiad

- Cydbwyso llwyth: mae `Order` yn cynnig llwy
- Oeri ôl-gilio esbonyddol: ar gyfer cymheiriaid sy'n methu'n barhaus, osgoi ag amser oeri sy'n tyfu drwy ddyblu, gyda'r uchafswm wedi'i gyfyngu gan `max_cooldown_ms`, ailosod y cyfrif oeri ar ôl ailgysylltu'n llwyddiannus
- Cysylltu croes-hedge: pan fo `hedge_ms` yn bositif, os yw'r prif alwad yn fwy na'r trothwy hedge heb gysylltu eto, cychwyn nod wrth gefn yn gynnar i gystadlu i gysylltu, a'r cyntaf i lwyddo sy'n cymryd drosodd y cysylltiad ac yn canslo'r gangen araf
- Ailgysylltu singleflight cyfochrog: ailddefnyddio [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), pan fydd sawl coroutine yn sbarduno ailgysylltu ar ôl colli cysylltiad ar yr un pryd, cânt eu cyfuno'n awtomatig yn yr un ymgais gysylltu

## Disgrifiad o'r rhyngwyneb

### Strategaeth dadansoddi a dewis nodau

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: diffinio a dadansoddi cymheiriaid yn swp, yn cefnogi IPv4, enwau parth, a'r fformat `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Sefydlu Cysylltiadau Hedge a Rheolwr Cysylltiadau

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: set cymheiriaid a ffurfweddiad ôl-ffacio, hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: cychwyn deialu dilyniannol neu hedge cyfochrog yn ôl dilyniant dewis `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, yn darparu dull `message()`

## Profion Cynhwysydd Lleol

Gellir defnyddio ffurfweddiad cynhwysydd o fewn y cyfeiriadur i efelychu methiant nod a newid byw, gweler [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
