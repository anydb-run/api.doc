# peer

Ĝenerala alte fidabileca konekta administrada biblioteko por pluraj samranguloj, kiu provizas elektadon de ŝarbalanca strategio, ekponencan retrokuŝan kuŝ-cirkuitrompon, solaflugan rekonektan kunfandon, interkalan hedĝan konektadon, kaj idempotent-sekuraj nefunkcia ŝaltilo.

Taua por scenaroj kun pluraj samrangaj PostgreSQL, Valkey aŭ ajnaj senstatuoj serveraj nodoj, kiuj apartigas konektan administradon de lega-skriba sekureca strategio: nur kiam la vokinto eksplicite indikas la operacion kiel idempotentan (`retry=true`) kaj la malsukces-kaŭzo estas transporta-ĉiza malkonekto, la rekonekto kaj riprovo ekzistas, evitante silentan re-ludadon de skribaj komandoj.

## Ekzemplo de uzo

Enkondu en `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Agordu liston de pluraj samranguloj, glatan pezan rondiradan strategion kaj interkalan hedĝ-lagon:

```moonbit
// Analizu la samrangulan ŝnuron (kiam port ne estas eksplicite indikita, uzas default_port)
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

// Nur por leg-nuraj aŭ idempotentaj operacioj aktivigu retry=true, kiu permesas ŝanți al la sekva samrangulo post malkonekto por riprovi
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algoritmoj kaj rapideco

- Ŝarbalanco: `Order` subtenas rapidan vojon por salti la ordigon kiam pezoj estas egalaj kaj nodoj ne kuŝas; `RoundRobin` implementas glatan pezan rondiradon kaj konstantan rapidan vojon por ununura nodo, kunegale disŝutas altpezan trafikon laŭ prioritata nivelo; `Random` bazas sur akumula provizoro de ne-nulaj pezoj
- Ekponencia retrokuŝa kuŝo: por kontinue malsukcesaj samranguloj, la kuŝtempo duobligiĝas kiel evitvojo, kun limo de `max_cooldown_ms`; post sukcesa rekonekto, la kuŝo-nombrilo nuligiĝas
- Interkala hedĝa konektado: kiam `hedge_ms` estas pozitiva, se la ĉefa vokiĝo superas la hedĝ-limon kaj konekto ankoraŭ ne establiĝis, la rezerva nodo anticipe aktivigiĝas por konkurreca konektado; tiu kiu unue sukcesas prenas la konekton kaj nuligas la malfastan branĉon
- Konkura solafluga rekonekto: reuzas [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); kiam pluraj koprocezoj samtempe trigas malkonektan rekonekton, ili aŭtomate kunfundiĝas en unu sama konektado

## Interfaca priskribo

### Noda analizo kaj elekt-strategio

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: difino kaj bulk-analizo de samrangaj nodoj, subtenante IPv4, domajnnonom kaj `[IPv6]:port` formaton
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedĝa konektado kaj konekta administrilo

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: samrangula aro kaj retrokuŝa, hedĝa agordo
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: laŭ la `PeerSet` elektopordo komencas sekvencan aŭ hedĝan konkuran vokiĝon
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, provante la `message()` metodon

## Loka kontenera testo

Oni povas uzi la konteneragordon en la direktorio por imiti nodo-faliĝon kaj retempŝalton, vgl. [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
