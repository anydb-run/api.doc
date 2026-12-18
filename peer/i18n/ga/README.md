# peer

Leabharlann ghinearálta ar bhainistiú ceangail ard-úsáideachta i measc iliomad comhpháirtí, a sholáthraíonn roghnú straitéise cothromaíochta luchtaithe, fuarú le héalú easpónantúil agus briseoirí ciorcaí, comhcheangal aonairíochta, coibhneas trasna chun ceangail a bhunú, agus aistriú teipithe atá sábháilte ó thaobh idempotence de.

Oiriúnach do chásanna ina bhfuil iliomad nód comhpháirtí PostgreSQL, Valkey nó nód freastalaí gan staid ar bith, a scarann bainistiú ceangail ó straitéisí sábháilteachta léitheoireachta agus scríbhneoireachta: ní dhéantar aistriú teipithe ná athiarracht ach amháin nuair a shonraíonn an ghlaoiteoir go soiléir go bhfuil an oibríocht idempotent (`retry=true`) agus nuair is é briseadh ar an tsraith iompair an chúis leis an teip, chun cosc a chur ar threoracha scríbhneoireachta a athsheoladh go ciúin.

## Sampla úsáide

I `moon.pkg`, cuir isteach:

```moonbit
import {
  "anydb/api/peer",
}
```

Cumraigh liosta iliomad comhpháirtí, straitéis rothlaithe chomhthromaíochta mín agus moill choibhneas trasna:

```moonbit
// Táscaire comhpháirtí a pharsáil (mura sonraítear port go soiléir, úsáidtear default_port)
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

// Níor cheart retry=true a ghníomhachtú ach do oibríochtaí léitheoireachta nó idempotent, rud a ligeann aistriú chuig an chomhpháirtí eile agus iarracht eile a dhéanamh tar éis briseadh
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algartaim agus feidhmíocht

- Cothromaíocht luchtaithe: Tacaíonn `Order` le bealach tapa a sheachaint socrú nuair nach bhfuil aon nód faoi fhuarú agus nuair atá meáchain chomhionann ann; cuireann `RoundRobin` rothlú chomhthromaíochta mín agus bealach tapa tairiseach do nód aonair chun feidhmiú, agus scaipeann sé tráchta ard-mheáchain go cothrom de réir leibhéil tosaíochta; déanann `Random` sampláil bunaithe ar chomhiomlán meáchain nach nialasach
- Fuarú le héalú easpónantúil: I gcás comhpháirtithe a theipeann orthu go leanúnach, seachnaítear iad trí thréimhse fuaraithe a dhúbailtear; tá teorainn uasta leagtha síos ag `max_cooldown_ms`, agus athshocraítear an comhaireamh fuaraithe tar éis ceangail nua a dhéanamh go rathúil
- Coibhneas trasna chun ceangail a bhunú: Nuair atá `hedge_ms` dearfach, má théann an glao príomh
- Athonnasc comhthimpeallach aon-thite: athúsáidtear [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); nuair a dhéanann ilchomhordanóir athnasc díchlú ag an am céanna, cuitear iad go huathoibríoch i gceangal amháin

## Sonraí eangaíl

### Díchur nod agus straitéis roghnú

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: sainmhíniú agus díchur baifh chomhchodarsán, tacaíocht le formáidí IPv4, ainmneacha host agus `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Ceangal frithsheachmhainneach agus bainisteoir ceanglacháin

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: socrú comhchodarsán, athchur isteach agus frithsheachmhainne
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: tosú diala seachtuil nó frithsheachmhainneacha de réir ord roghna `PeerSet`
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`; cuitear an modh `message()` ar fáil

## Tástáil coimeádlaigh áitiúil

Is féidir an chumraíocht choimeádlaí sa phasraic a úsáid chun easnamh nod agus meidh ar am fíor a shimidiú, féach ar [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
