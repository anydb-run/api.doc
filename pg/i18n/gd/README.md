# pg

Neach-dèiligidh asioncronach PostgreSQL air a chur an gnìomh ann am MoonBit a-mhàin, stèidhichte air pìoban co-roinnte agus sreath-tar-chuir a bheir taic do Wasm-GC airson Native agus Cloudflare Workers `cloudflare:sockets`.

A' toirt taic do dhearbhadh SCRAM-SHA-256 / MD5 / teacsa-soilleir, ùrachadh Direct TLS agus StartTLS, iarrtasan pìoba co-shìnte, cùis `with_tx` aon-ghabhail le tilleadh fèin-obrachail, tasgadh-cach

## Eisimpleir cleachdaidh

Cuir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Ceangail ri PostgreSQL aon-nod tro shreang ceangailheadh agus ruith iarrtasan co-chothromach is dealbhan:

```moonbit
// Tog roghainn tro URI agus cleachd with_client airson dùnadh fèin-ghlacadh
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Ath-chleachdadh pìoban co-chothromach ann an ceangal aonair is buaidh chasg ro-earrachaidh
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Dealbh dhàimheil: nuair a thogear mearachd no nuair a ghabhatar air ais gu asioncrach, cuir ROLLBACK tro protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Cuir an gnìomh ruitheadh àrd-fhuasglachaidh is ath-uchdair aon-leughaidh airson mòran nòid PostgreSQL co-ionann:

```moonbit
// Taic le parsadh sreangan ceangailheadh iomhairt a chomharrach le comharran còmhaig is ceangalheadh an aghaidh hùaidh
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() a' cur an gnìomh eadar-aghaidh Executor, a' sùbhadh tro mhilleadh agus a' nochdadh gu sàbhailte nuair a bhrisear an t-seòrsadh
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Chan eil iarrtasan sgrìobhaidh a' nochdadh gu sàmhach às deidh briseadh ceangal
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Dealbhadh àrdachadh pàirfòmalachd

- Co-roinn [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` co-thàthachadh micro-batch dà-iùil (`auto_pipeline` fosglaichte gu àbhaisteach, faodar a chothlamadh no a dhùnadh le `auto_pipeline` agus `auto_pipeline_limit`): iarrtasan co-chothromach air an aon cheangal a' siubhal tro chiseach micro-batch sgrìobhaidh airson seòrsachadh aon-fhillte, freagairtean a' faighinn an àite ann an òrdugh sreathach tro cho-routine Luchdair-Neach-leantainn
- Dùnadh iarrtasan às an t-siostam is seallbheachd: `Client` a' taomhadh `BackendKeyData` san ùine sgeilp, faodar `cancel_query()` a chleachdadh gus `CancelRequest` a chur gus iarrtasan mall an t-seirbheiseach a chur dheth, taic le `cancel_on_timeout` airson dùnadh gu ùine mheasgte agus `on_query` airson ùine SQL a thomhas
- `COPY` sruthadh a-steach is a-mach: tro shianal dachaidh, taic choimhearsnach le `copy_in` airson sgrìobhadh meatais is `copy_out` airson glèidheadh frèam frèam, còmhla ri pool ceangailheadh fo sheata `Pool` airson dealbhan co-chothromach a sgaoileadh
- `@lru.Lru` casg nan earraighean ro-earraichte, codeadh nan colbhan toraidh dà-dhìricheadh is aon-ghluasad aonachd: SQL aon-ghleusd air a chasg le OID nan paramadair, nuair a thèid a' chiad bhlaigh a chur san chasg, `result_formats` air an toirt gu crìoch le `@pg_proto.supports_binary_result`, nuair a bhuaidh e air a' chasg, na colbhan le comas codeadh dà-dhìricheadh aig àbhaist a' faighinn foirm toraidh dà-dhìricheadh fhad 's a tha `type_map` cuimsichte no colbhan dàta làimhe a' cumail foirm tacsain; nuair a bhithear a' tòrr iarrtasan fuar aon-ghleusd, a' cleachdadh `@rt.Waiter` airson iarrtasan ro-earrachaidh a chur an aghaidh; nuair a thèid an casg a chur dheth, a' cur `Close(S)` a-steach do shiubhal aon-ghnàthachd aig an t-seòrsa ùr
- Dìon staid dealbha: a' cur casg air `BEGIN`, `COMMIT`, `ROLLBACK` a chur a-mach bho `with_tx`; ann an `with_tx`, nuair a thachras mì-cheàrr no `@rt.race` a-muigh, a' cur `ROLLBACK` a-mach ann an roinn nach gabh a cur dheth

## Mìneachadh eadar-aghaidh

### Roghainnean is neach-cleachdaidh aon-nod

- `Config::from_url(url)`: parsadh sreangan ceangailheadh `postgres://` / `postgresql://`, taic le `sslmode` (`prefer` / `allow` a' cur `tls_optional`, a' tilleadh gu tacsain nuair a dhìtear TLS leis an t-seirbheiseach; `require` / `verify-*` a' feàrrachadh TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` agus `auto_pipeline`; `Config` a' gabhail ri `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` agus roghainn `dialer`
- `Client`: `connect(conf)`、`connect_with(tr, conf)`、`with_client(conf, f)`、`query`、`query_one`、`query_scalar`、`exec`、`simple_query`、`with_tx`、`ping()`、`copy_in`、`copy_out`、`backend_key`、`cancel_query`、`auto_pipeline_enabled`、`flush_count`、`is_idle()`、`is_closed()`、`in_transaction()`、`transaction_status()`、`server_parameter(name)`、`next_notification()`、`try_next_notification()`、`take_notices()`、`set_type_decoder`、`close()`、`close_graceful()`
- `Notification`: structa fios asioncrach, a' gabhail a-steach `pid`、`channel`、`payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: pool ceangailheadh asioncrach fo sheata le comharra, taic le `with_conn`、`with_tx`、`idle_count()`、`total_count()`、`is_closed()`、`close()` agus a' cur `Executor` an gnìomh
- `Executor`, `Tx`, `QueryResult`, `Row`: Feumaidh neach a tha a' cur `Executor` an gnìomh a-mhàin `query` agus `simple_query` a thoirt seachad; tha `query_one` agus `exec` a' toirt seachad giùlan àbhaisteach stèidhichte air `query`

### Clients co-ionann àrd-ruigsinneachd agus seòrsaichean mearachd

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Le `node : Config`, ath-chleachd teampall rèiteachaidh aon-nòd, agus co-aontaich e le cruinneachadh nòdan co-ionann agus paramadairean dàil is còmhdach, air an sgeuladh le [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Dèan `Executor` airson sligean-leughaidh agus thoir seachad `query_scalar`, gus am faod loidsig an stòrais eadar nòdan co-ionann fo-sgrìobhaidh no an aon phrìomh shuidheachadh eadar-ghluasad
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; thoir seachad dòighean `is_transport()` agus `message()`

Faic [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) airson còdachadh is de-chòdachadh a' phròtacail ìosal.

## Deuchainnean còmhainn ionadail

Tha àrainneachd deuchainn PostgreSQL SCRAM-SHA-256 le dà nòd san dreach; faic [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Suidhich `ANYDB_LIVE_DOCKER=1` agus ruith `moon test --target native pg` gus deuchainnean eadar-ghnìomhach end-to-end fìor-dhatabais a chur an gnìomh.
