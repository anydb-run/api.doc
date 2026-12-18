# pg

Kliyenteke async ya PostgreSQL ku tenê bi MoonBit hatiye pêk anîn, li ser bingeha pipeline û qata veguhastinê ya hevpar armancên Native û Cloudflare Workers `cloudflare:sockets` Wasm-GC piştgirî dike.

SCRAM-SHA-256 / MD5 / rastkirina nasnameya nivîsa zelal, Direct TLS û bilindkirina StartTLS, daxwazên pipeline yên hevdem, transaksiyonên taybet yên `with_tx` bi rollbacka otomatîk, cacheya daxuyaniyên pêşberê ya kapasîteya sabît li ser `@lru.Lru`, yekkirina pêşberkirinê di cache-miss de bi yek round-trip, kanala agahdarkirinên async ya `LISTEN` / `NOTIFY`, havza girêdanên sînorbar (`Pool`) û failover û çêkirina girêdana hedged ji bo gelek peeran (`PeerClient` û `ReadOnly`) piştgirî dike.

## Mînaka bikaranînê

Di `moon.pkg` de têxe:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Bi rêzeza girêdanê re bi PostgreSQLê yek-node ve girêbe û lêpirsîn û transaksiyonên hevdem bimeşîne:

```moonbit
// Mîhengê bi URIyê ava bike û bi with_client re girtina otomatîk birêve bibe
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Di heman girêdanê de bikaranîna pipeline ya hevdem û bûyîna cache-hit ya pêşberê
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Transaksiyona taybet: dema ku fonksiyon çewtiyê avêje an betalkirina async rû bide, bi protect_from_cancel re ROLLBACK bişîne
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Ji bo nodeên PostgreSQL ên multi-peer rêveberiya rêya availability bilind û dubarekirina tenê-xwendinê çalak bike:

```moonbit
// Şîrovekirina rêzeza girêdana gelek nodean ku bi commas veqetî ye û çêkirina girêdana hedged piştgirî dike
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() rûberê Executor dipêçe; dema ku veguhastin qut dibe failover dike û bi ewlehî dubare dike
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Lêpirsînên nivîsandinê piştî qutbûna girêdanê bi bêdengî nayên dubarekirin
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Sêwirana optimîzasyona performansê

- Yekkirina mîkro-batch a full-duplex ya `Pipeline` ya [conn](https://github.com/anydb-run/api/tree/main/conn) ya hevpar (`auto_pipeline` bi default vekirî ye, dikare bi `auto_pipeline` û `auto_pipeline_limit` ve were rêzkirin an girtin): daxwazên hevdem li ser heman girêdanê di perçeyên planifikasyonê de wek mîkro-batch nivîsînê tên yekkirin û dişînin; bersiv di korutînên xwendinê yên Leader-Follower de li gor rêzika xetê tên cîhkirin
- Betalkirina lêpirsînê ya derveyî-band û çavdêrî: `Client` di qonaxa handshake de `BackendKeyData` tomar dike, dikare bi `cancel_query()` re `CancelRequest` bişîne da ku lêpirsînên hêdî yên serverê rawestîne; `cancel_on_timeout` ji bo betalkirina bi demjimêr û hooka `on_query` ji bo tomar kirina dema SQLê piştgirî dike
- Import/exporta streaming ya `COPY`: bi kanalek taybet re nivîsandinên batch ên `copy_in` û derxistina bi callback ya frame-frame ya `copy_out` bi awayekî sync piştgirî dike; bi havza girêdanên sînorbar `Pool` re transaksiyonên hevdem vediqetîne
- Cacheya daxuyaniyên pêşberê ya `@lru.Lru`, şîrovekirina binary ya stûnên encamê û deduplîkasyona single-flight: ji bo SQLên bi heman şekl, handleên pêşberê li gor OIDyên parametreyan di cacheyên parçekirî de tên hilanîn; dema ku yekem tablo tê çêkirin û dikeve cacheyê, `result_formats` li gor `@pg_proto.supports_binary_result` pêş-tê hesibandin; di cache-hit de, dema bicihkirinê, ji stûnên ku şîrovekirina binary ya xwerû piştgirî dikin formata binary tê xwestin, lê ji bo `type_map` ya custom an stûnên date/time formata nivîsê tê hiştin; dema ku heman SQL bi cold-start hevdem were meşandin, daxwazên pêşberê bi `@rt.Waiter` re tên yekkirin; dema ku hûr ji cacheyê tê derxistin, peyama `Close(S)` dikeve yek round-trip ya daxuyaniya nû
- Parastina rewşa transaksiyonê: şandina `BEGIN`, `COMMIT`, `ROLLBACK` yên bê-parastin li derveyî `with_tx` asteng dike; dema ku di hundurê `with_tx` de exception çêdibe an ji aliyê `@rt.race` ya derveyî ve tê betalkirin, di qada ne-betalkar de `ROLLBACK` vedigere

## Daxuyaniya rûberan

### Mîheng û kliyenta yek-node

- `Config::from_url(url)`: şîrovekirina rêzeza girêdana `postgres://` / `postgresql://`, piştgirî dike `sslmode` (`prefer` / `allow` `tls_optional` saz dike, dema ku server TLS red dike vedigere nivîsa zelal; `require` / `verify-*` TLS dixwaze), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` û `auto_pipeline`; `Config` herwiha mîhengên `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` û `dialer` piştgirî dike
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: struktura agahdarkirina async, `pid`, `channel`, `payload` dihewîne
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: havza girêdanên async ya sînorbar li ser semaforê, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` piştgirî dike û `Executor` jî pêk tîne
- `Executor`、`Tx`、`QueryResult`、`Row`：Pêkanînerê `Executor` divê tenê `query` û `simple_query` peyda bike; `query_one` û `exec` li ser bingeha `query` wekî pêkanîna standard têne peyda kirin

### Xerîkara heval-hêvî bi berdewamiya bilind û cureyên xeletiyê

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：Bi rêya `node : Config` şablona mîhengê ya yek-çermî ji nû ve bi kar tîne, û bi komê çermên heval-hêvî re parametreyên paşveketin û hedge vedigire, ji aliyê [peer](https://github.com/anydb-run/api/tree/main/peer) ve tê birêvebirin
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：Ji bo rêçên tenê-xwendinê `Executor` pêk tîne û `query_scalar` peyda dike, da ku lojîka depoyê bikaribe çermên jêrîn ên heval-hêvî an heman çermê sereke biguhezîne
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`，metodên `is_transport()` û `message()` peyda dike

Ji bo kodkirin û vekodkirina protokola bindest, binêre [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Testkirina konteynera herêmî

Di nav peldankê de hawîrdoreke testê ya PostgreSQL bi du çerm û SCRAM-SHA-256 heye; binêre [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). `ANYDB_LIVE_DOCKER=1` saz bike û `moon test --target native pg` bide xebitandin da ku testên entegre yên dawiya-dawiya bingeha daneyên rastîn pêk bên.
