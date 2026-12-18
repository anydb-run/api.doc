# pg

MoonBit تىلىدا پۈتۈنلەي قىلىنغان تەسەددىي PostgreSQL مۇشەركى، ئورتاق ۋە ھەمبەھىر بىلەن يەتكۈزۈش قاتلامى ئاساسىدا Native ۋە Cloudflare Workers `cloudflare:sockets` Wasm-GC نىشانىنى قوللايدۇ.

SCRAM-SHA-256 / MD5 / ئوچۇق پارول ئىسپاتى، Direct TLS ۋە StartTLS يۇقىرىلىش، تەڭپىڭلىك ھەمبەھىر تەلەپى، `with_tx` ئالاھىدە ئاپتوماتىك قايتا ھەمبەھىر ئىشەنچلىك، `@lru.Lru` ئاساسىدا سىغىمى بەلگىلەنگەن ئالدىن تەييارلانغان بۇيرۇق كەشىپ قاتلامى، يەككە قاراش-قايتۇرۇشتا كەشىپ قاتلامى توغرىسىز بولغاندا ئالدىن تەييارلاشنى بىرلەشتۈرۈش، `LISTEN` / `NOTIFY` تەسەددىي ئۇچۇر بېرىش يولى، چەكلەنگەن ئۇلىنىش كۇپۇرتىسى (`Pool`) ۋە كۆپ يانابەھىر خاتالىق يۆتكەش بىلەن ئاسكەردە ھالدا ئۇلىنىش (`PeerClient` ۋە `ReadOnly`).

## قوللىنىش مىسالى

`moon.pkg` دا كىرگۈزۈش:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

ئۇلىنىش بېتىسى ئارقىلىق يەككە PostgreSQL غا ئۇلىنىپ تەڭپىڭلىك سوئال ۋە ئىشەنچلىكنى ئىجرا قىلىش:

```moonbit
// URI ئارقىلىق تەنقىم تۈزۈش ۋە with_client ئارقىلىق ئاپتوماتىك باشقۇرۇپ تاقاش
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // بىر ئۇلىنىش ئىچىدە تەڭپىڭلىك ھەمبەھىر قايتا ئىشلىتىش ۋە ئالدىن تەييارلاش كەشىپ قاتلامى توغرىسى
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // ئالاھىدە ئىشەنچلىك: فۇنكسىيە خاتالىق ئاتقاندا ياكى تەسەددىي بىكار قىلىنغاندا protect_from_cancel ئارقىلىق ROLLBACK يوللاش
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

كۆپ يانابەھىر PostgreSQL تۈگۈنلىرىگە قارىتا يۇقىرى ئىشەنچلىك يۆتكىلىش يوللىرىنى ۋە پەقەت ئوقۇش قايتا سىنىقىنى قوزغىتىش:

```moonbit
// نۇرۇق بىلەن ئايرىلغان كۆپ تۈگۈنلىك ئۇلىنىش بېتىسىنى ئۈنۈملەشتۈرۈش ۋە ئاسكەردە ھالدا ئۇلىنىشنى قوللاش
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor ئارالاشمىسىنى كەڭەيتكەن، يەتكۈزۈش ئۈزۈلگەندە خاتالىق يۆتكەش قىلىپ بىخەتەرلىك بىلەن قايتا سىنىيدۇ
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // يېزىش سوئالى ئۈزۈلگەندە سۈكۈتتە قايتا يوللانمايدۇ
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## ئىقتىدارلىق ئىسپىرىملىك لايىھىسى

- ھەمبەھىر [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` تولۇق قوش تەرەپلىك كىچىك توپلۇق بىرلەشتۈرۈش (`auto_pipeline` تەبىئىي ھالدا ئېچىلغان، `auto_pipeline` ۋە `auto_pipeline_limit` ئارقىلىق رەڭگىلەش ياكى تاقاشقا بولىدۇ): بىر ئۇلىنىشتىكى تەڭپىڭلىك تەلەپلەر ۋاقىت بۆلۈكچىسى ئارقىلىق كىچىك توپلۇق يېزىپ بىرلەشتۈرۈلۈپ چىقىرىلىدۇ، جاۋابلار Leader-Follower ئوقۇش تەسەددىي قاتلامىدا سىزىق تەرتىپى بويىچە ئورنىغا قايتۇرۇلىدۇ
- تاشقى سوئالنى بىكار قىلىش ۋە كۆرۈنۈرلۈكلىك: `Client` قول تۇتۇش باسقۇچىدا `BackendKeyData` نى تەڭگىلىدۇ، `cancel_query()` ئارقىلىق `CancelRequest` يوللاپ مۇلازىمەت تەرەپتىكى ئاستا سوئالنى توختىتىشقا بولىدۇ، `cancel_on_timeout` بىلەن ۋاقىتلىق بىكار قىلىش ۋە `on_query` بېلىقى ئارقىلىق SQL ۋاقىت قىلىنىشنى تەڭگىلەش قوللايدۇ
- `COPY` تۇتاشما كىرگۈزۈش-چىقىرىش: ئالاھىدە يول ئارقىلىق ئىختىيارىي ھالدا `copy_in` توپلۇق يېزىش ۋە `copy_out` ھەر بىر كادىرغا بولغان قايتۇرما ئىخىراچقۇچىنى قوللايدۇ، چەكلەنگەن ئۇلىنىش كۇپۇرتىسى `Pool` بىلەن تەڭپىڭلىك ئىشەنچلىكنى ئايرىپ ساقلايدۇ
- `@lru.Lru` ئالدىن تەييارلاش كەشىپ قاتلامى، ئىككىلىك نەتىجە تۈركۈم دېكودلاش ۋە يەككە يوللانما ئايرىش: بىر خىل شەكىللىك SQL پارامېتر OID بويىچە پارچىلەپ ئالدىن تەييارلاش ۋاكالەتنى كەشىپ قاتلامىدا ساقلايدۇ؛ تۇنجى قېتىم جەدۋەل قۇرۇپ كەشىپ قاتلامىغا كىرگەندە `@pg_proto.supports_binary_result` ئاساسىدا `result_formats` نى ئالدىن ھېسابلايدۇ، كەشىپ قاتلامى توغرىسى بولغاندا تەبىئىي ئىككىلىك دېكودلاش ئىمكىنى بار تۈركۈملەر ئۈچۈن ئىككىلىك نەتىجە فورماتى سوراليدۇ، ئالاھىدە `type_map` ياكى ۋاقىت-سانا تۈرۈملىرى ئۈچۈن تېكىست فورماتى ساقلىنىدۇ؛ تەڭپىڭلىك سىرتقى قوزغىلىشتا بىر خىل SQL ئۈچۈن `@rt.Waiter` ئارقىلىق ئالدىن تەييارلاش تەلەپلىرىنى بىرلەشتۈرىدۇ؛ كەشىپ قاتلامىدىن چىقىرىلغاندا `Close(S)` ئۇچۇرى يېڭى بۇيرۇقنىڭ يەككە قاراش-قايتۇرۇشىغا بىرلەشتۈرۈلىدۇ
- ئىشەنچلىك ھال ساقلاش: `with_tx` سىرتىدا يالغۇز `BEGIN`، `COMMIT`، `ROLLBACK` يوللاشنى توسىدۇ؛ `with_tx` ئىچىدە بېخاتەرلىك ياكى سىرتتىن `@rt.race` بىكار قىلىنغاندا، بىكار قىلالمايدىغان رايوندا `ROLLBACK` قايتۇرۇلىدۇ

## ئارالاشما چۈشەندۈرىشى

### تەنقىم ۋە يەككە مۇشەركى

- `Config::from_url(url)`: `postgres://` / `postgresql://` ئۇلىنىش بېتىسىنى ئۈنۈملەشتۈرۈش، `sslmode` قوللايدۇ (`prefer` / `allow` ئۈچۈن `tls_optional` قۇيۇلىدۇ، مۇلازىمەت تەرەپ TLS نى رەت قىلغاندا ئوچۇق يېزىققا قايتىدۇ؛ `require` / `verify-*` ئۈچۈن TLS تەلەپ قىلىنىدۇ)، `sslrootcert`، `sslnegotiation=direct`، `application_name`، `connect_timeout` ۋە `auto_pipeline`؛ `Config` قوشۇمچە `cancel_on_timeout`، `on_query`، `query_timeout_ms`، `stmt_cache_capacity` ۋە `dialer` تەنقىمىنى قوللايدۇ
- `Client`: `connect(conf)`، `connect_with(tr, conf)`، `with_client(conf, f)`، `query`، `query_one`، `query_scalar`، `exec`، `simple_query`، `with_tx`، `ping()`، `copy_in`، `copy_out`، `backend_key`، `cancel_query`، `auto_pipeline_enabled`، `flush_count`، `is_idle()`، `is_closed()`، `in_transaction()`، `transaction_status()`، `server_parameter(name)`، `next_notification()`، `try_next_notification()`، `take_notices()`، `set_type_decoder`، `close()`، `close_graceful()`
- `Notification`: تەسەددىي ئۇچۇر بېرىش قۇرۇلمىسى، `pid`، `channel`، `payload` نى ئۆز ئىچىگە ئالىدۇ
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: سېگنال ئاساسىدا چەكلەنگەن تەسەددىي ئۇلىنىش كۇپۇرتىسى، `with_conn`، `with_tx`، `idle_count()`، `total_count()`، `is_closed()`، `close()` نى قوللايدۇ ۋە `Executor` نى ئەمەلىيەشلەندۈرىدۇ
- `Executor`، `Tx`، `QueryResult`، `Row`: `Executor` ئەمەلگە ئاشۇرغۇچى تەرەپ پەقەت `query` ۋە `simple_query` نى تەمىنلىسىلا يېتەرلىك؛ `query_one` ۋە `exec` بولسا `query` ئاساسىدا كۆڭۈلدىكى ئەمەلگە ئاشۇرۇشنى تەمىنلەيدۇ

### يۇقىرى ئىشەنچلىك تەڭداش خېرىدار ۋە خاتالىق تۈرلىرى

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` ئارقىلىق بىر تۈگۈنلۈك تەڭشەك قېلىپىنى قايتا ئىشلىتىپ، تەڭداش تۈگۈنلەر توپلىمى ۋە چېكىنىش، تەڭپۇڭلاشتۇرۇش پارامېتىرلىرى بىلەن بىرلەشتۈرۈپ [peer](https://github.com/anydb-run/api/tree/main/peer) تەرىپىدىن تەڭشەپ ئىجرا قىلىنىدۇ
- `PeerClient`: `connect(conf)`، `with_peer(conf, f)`، `read_only()`، `exec`، `query`، `query_one`، `query_scalar`، `simple_query`، `with_tx`، `ping()`، `active_peer()`، `is_closed()`، `reconnect()`، `close()`
- `ReadOnly`: پەقەت ئوقۇش يوللىنىشى ئۈچۈن `Executor` نى ئەمەلگە ئاشۇرۇپ، `query_scalar` نى تەمىنلەيدۇ؛ بۇ ئامبار لوگىكىسىنىڭ تەڭداش قوشۇمچە تۈگۈن ياكى ئوخشاش باش تۈگۈن ئىستېكىغا ئالماشتۇرۇشىغا ياراملىق
- `PgError`: `Transport(String)`، `Protocol(String)`، `Auth(String)`، `Server(@pg_proto.ServerError)`، `Decode(String)`، `Timeout`، `Closed`؛ `is_transport()` ۋە `message()` ئۇسۇللىرىنى تەمىنلەيدۇ

تۆۋەن قاتلامدىكى پروتوكولنىڭ كودلاش-كوددىن ئايرىلىشىغا [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) دىن قاراڭ.

## يەرلىك قاپ سىناقلىرى

قاتلام ئىچىدە ئىككى تۈگۈنلۈك PostgreSQL SCRAM-SHA-256 سىناق مۇھىتى بار؛ [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) غا قاراڭ. `ANYDB_LIVE_DOCKER=1` نى تەڭشەپ، `moon test --target native pg` نى ئىجرا قىلسىڭىز، ھەقىقىي سانلىق مەلۇماتلار ئامبىرىنىڭ ئۇچتىن-ئۇچقا بىرلەشمە سىناقلىرىنى ئىجرا قىلالايسىز.
