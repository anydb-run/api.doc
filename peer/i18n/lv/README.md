# peer

Vispārīga, augstas pieejamības pieslēguma pārvaldības bibliotēka vairākiem peer mezgliem, kas nodrošina slodzes līdsvēsošanas stratēģijas izvēli, eksponenciālu atkāpšanās atdzesēšanu ar drošinātāju, vienkāršota atkārtota savienojuma apvienošanu, savītu izlīdzinātu savienojuma izveidi un idempotentu, drošu pārslēgšanu.

Pieteikta vidēm, kurām ir vairāki peer PostgreSQL, Valkey vai jebkuri bezstāvokļa servera mezgli; atdala pieslēguma pārvaldību no lasīšanas un rakstīšanas drošības stratēģijas: atkārtots savienojums un atkārtošana notiek tikai tad, ja izsaucejs skaidri norāda, ka darbība ir idempotenta (`retry=true`), un kļūdas iemesls ir transporta slāņa savienojuma pārtraukums, tādējādi tiek novērsta rakstīšanas komandu klusā atkārtota izpilde.

## Lietošanas piemērs

Iekļaujiet `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Konfigurējiet peer mezglu sarakstu, gludu svara balstītu apskates stratēģiju un savīto izlīdzināto aiztveri:

```moonbit
// Apstrādā peer mezgla virkni (ja ports nav skaidri norādīts, tiek izmantots default_port)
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

// retry=true iestata tikai lasīšanas darbībām vai idempotentām operācijām, ļaujot pēc savienojuma pārtraukuma pāriet uz nākamo peer mezglu atkārtotam mēģinājumam
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmi un veiktspēja

- Slodzes līdsvēsošana: `Order` nodrošina ātro ceļu, kas izlaiž kārtošanu, ja svari ir vienādi un nav atdzesēšanas režīmā esošu mezglu; `RoundRobin` implementē gludu, svariem saskaņotu apskati un konstantes ātro ceļu viena mezgla gadījumā, vienmērīgi izplatot plūsmu ar lieliem svariem pa prioritāšu līmeņiem; `Random` balstās uz kumulatīvo paraugdalašanos, izmantojot nenulles svarus
- Eksponenciālā atkāpšanās atdzesēšana: peer mezgliem ar sekvenciālām kļūdām tiek piemērots divkāršojamais atdzesēšanas laiks, kura augšējā robeža ir ierobežota ar `max_cooldown_ms`; pēc sekmīga savienojuma atjaunošanas atdzesēšanas skaitītājs tiek iestatīts uz nulles
- Izlīdzinātā savienojuma izveide: ja `hedge_ms` ir pozitīvs un galvenais savienojums pārsniedz izlīdzināšanas slieksni, netiekoties savienojumam, rezerves mezgls tiek aktivizēts konkurējošam savienojumam; pirmais, kam ir sekmīga izveide, pārņem savienojumu un atceļ lēno zaru
- Konkurenta vienkāršotā atkārtotā savienojuma apvienošana: izmantojot [singleflight](https://github.com/anydb-run/api/tree/main/singleflight), ja vairākas korotīnes vienlaikus izsauc atkārtotu savienojumu pēc pārtraukuma, tās tiek automātiski apvienotas vienā savienojuma izveidē

## Interfeisa apraksts

### Mezglu apstrāde un izvēles stratēģijas

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: peer mezglu definīcija un krājuma apstrāde, atbalsta IPv4, domēnu nosaukumus un `[IPv6]:port` formātu
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Izlīdzinātā savienojuma izveide un pieslēguma pārvaldītājs

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: peer mezglu kopa un atkāpšanās un izlīdzināšanas konfigurācija
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: saskaņā ar `PeerSet` izvēles secību izpilda secīgu vai izlīdzinātu konkurento savienojumu
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, piedāvā `message()` metodi

## Lokālie konteineru testi

Var izmantot katalogā esošo konteiniera konfigurāciju, lai simulētu mezglu apstāšanos un reāllaika pārslēgšanu, skatīt [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
