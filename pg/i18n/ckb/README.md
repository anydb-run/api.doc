# pg

کڕێنتەرێکی ئەسینکڕۆنی PostgreSQL کە بە تەواوی بە MoonBit جێبەجێ کراوە؛ بە پشتبەستن بە پایپلاینی هاوبەش و چینەی گواستنەوە، ئامانجەکانی Wasm-GC بۆ Native و Cloudflare Workers `cloudflare:sockets` پشتگیری دەکات.

پشتگیری ڕیکلامی SCRAM-SHA-256 / MD5 / دەقی ڕووت، Direct TLS و بەرزکردنەوەی StartTLS، داواکاریی پەنجوێری هاوتا، ڕوونەکی کارلێکی خودکار لە `with_tx`، کاشی ڕیکلامی پیشەی بنەڕەتی `@lru.Lru` بە جێی دیاریکراو، یەکگرتنی ڕیکلامی پیشە لە کاتی نەهێنانی کاش لە یەک چوینەوە، ڕێڕەوی ڕاگەیاندنی نەرمی `LISTEN` / `NOTIFY`، پۆلی پەیوەندی سنووردار (`Pool`) و گواستنەوەی کەوتنەخوێ و دروستکردنی پەیوەندی ڕکابەرە (`PeerClient` و `ReadOnly`).

## نموونەی بەکارهێنان

لە `moon.pkg`-دا بیکاربهێنە:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

پەیوەندیکردن بە PostgreSQL یەکەکە لە ڕێگەی زنجیرەی پەیوەندی و جێبەجێکردنی داواکاری و کارلێکی هاوتا:

```moonbit
// دروستکردنی ڕێکخستن لە ڕێگەی URI و درایزکردنی خۆکار لە ڕێگەی with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // بەکارهێنانەوەی پەنجوێری هاوتا و نەهێنانی کاشی ڕیکلامی پیشە لە یەک پەیوەندی
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // کارلێکی ڕوونەکی: کاتی هەڵە لە فەنکشن یان هەڵگیرساندنی نەرم، ROLLBACK لە ڕێگەی protect_from_cancel نێردران
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

چالاککردنی ڕێڕەوەی بەردەستبوونی بەرز و دووبارە هەوڵدانی تەنها-خوێندنەوە بۆ نۆدی PostgreSQL ڕکابەرە:

```moonbit
// پشتگیری شیکردنەوەی زنجیرەی پەیوەندیی نۆدی زۆر بە جیاکراوی کەسڕی و دروستکردنی پەیوەندی ڕکابەرە
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() API ی Executor هەڵگرتووە، کاتی کەوتنەخوێی گواستنەوە failover و هەوڵدانی سەلامەتی جێبەجێ دەکرێت
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // داواکاریی نووسین لە دوای کەوتنەخوێ بە شێوەی نەڕادەربڕاو دووبارە ناکرێتەوە
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## دیزاینی باشترکردنی خێرایی

- پێکدادانی مایکرۆباتی دووئاوای تەواو لە [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` (`auto_pipeline` بەدوای چالاکە، لە ڕێگەی `auto_pipeline` و `auto_pipeline_limit` دەگۆڕدرێت یان خۆڵدەکرێتەوە): داواکاریی هاوتای هاوشێوە لە سەر یەک پەیوەندی بە ڕێگەی خەریککردنەوەی تەنقید و پێکدادانی مایکرۆباتی نووسین نێردران، وە بڕیادان لە ڕووداوی Leader-Follower-ی خوێندنەوەدا بە ڕیزەی پەیوەندییەکە دەگەڕێنرێنەوە
- هەڵگیرساندنی داواکاری لە دەرەوەی ڕووداوەکان و چاودێری: `Client` لە قۆناغی دەستپێککردن (handshake) `BackendKeyData` تۆمار دەکات، لە ڕێگەی `cancel_query()` `CancelRequest` بۆ ڕاوەستاندنی داواکاریی هێدی سەرنامەی نێردران، پشتگیری `cancel_on_timeout` بۆ هەڵگیرساندنی دیاریکراو و ڕەوتی `on_query` بۆ تۆمارکردنی کاتی SQL
- ھەڵگرتن و بڵاوکردنەوەی ڕووداوانی `COPY`: لە ڕێگەی ڕێڕەوی ڕوونەکی ڕاستەوخۆ `copy_in` بۆ نووسینی دەرهێڵ و `copy_out` بۆ دەرکردنی ڕووداوان بە ڕووداوی وەڵامەوە (callback) پشتگیری دەکرێت، لەگەڵ پۆلی پەیوەندی سنووردار `Pool` بۆ جیاکردنەوەی کارلێکی هاوتا
- کاشی ڕیکلامی پیشەی `@lru.Lru`، شیکردنەوەی ستوونی ئەنجامی باینەری و یەکجار ڕەوتکردن: SQL ی هاوشێوە بە بنەڕەت OID ی پارامێتەر جیاکراوەی کاشی ڕیکلامی پیشەی ڕێگە دەدات؛ لە قۆناغی یەکەمی دروستکردنی تەبلە کاشدا بەپێی `@pg_proto.supports_binary_result` `result_formats` پێشوازیی دەکرێت، کاتی نەهێنانی کاش لە جێبەجێکردندا ستوونەکانی توانای شیکردنەوەی باینەری ڕەسەن ڕێکەوتی باینەری دەپرسێن و ستوونە `type_map` ی تایبەت یان ڕۆژژمێر و کات بە ڕێکەوتی دەقی دەمێنرێنەوە؛ لە کاتی دەستپێکی ساردی هاوتای هاوشێوە SQL ڕووداوەکانی ڕیکلامی پیشە بە ڕێگەی `@rt.Waiter` یەکدەکرێنەوە؛ کاتی لابردنی کاش ڕووداوی `Close(S)` لەگەڵ ڕووداوی یەکی نوێ یەکدەکرێتەوە
- پاراستنی ئەنجومەنی کارلێکی: ڕێگەدانەشتن بە نێردنی `BEGIN`، `COMMIT`، `ROLLBACK` ی ڕووت لە دەرەوەی `with_tx`؛ کاتی هەڵە لە ناوەوەی `with_tx` یان هەڵگیرساندنی `@rt.race` ی دەرەکی، لە قەداغی هەڵگیرساندنی تەواو `ROLLBACK` دەگەڕێنرێتەوە

## ڕوونکاری API

### ڕێکخستن و کڵیێنتی یەکەکە

- `Config::from_url(url)`: شیکردنەوەی زنجیرەی پەیوەندی `postgres://` / `postgresql://`، پشتگیری `sslmode` (`prefer` / `allow` بە `tls_optional` ڕێکدەخەن، کاتی سەرنامە TLS-ی ردکردن، دەگەڕێتەوە بۆ دەقی ڕووت؛ `require` / `verify-*` TLS داوای دەکات)، `sslrootcert`، `sslnegotiation=direct`، `application_name`، `connect_timeout` و `auto_pipeline`؛ `Config` بەدوای پشتگیری `cancel_on_timeout`، `on_query`، `query_timeout_ms`، `stmt_cache_capacity` و `dialer` ڕێکخستنی هەڵگرتووە
- `Client`: `connect(conf)`، `connect_with(tr, conf)`، `with_client(conf, f)`، `query`، `query_one`، `query_scalar`، `exec`، `simple_query`، `with_tx`، `ping()`، `copy_in`، `copy_out`، `backend_key`، `cancel_query`، `auto_pipeline_enabled`، `flush_count`، `is_idle()`، `is_closed()`، `in_transaction()`، `transaction_status()`، `server_parameter(name)`، `next_notification()`، `try_next_notification()`، `take_notices()`، `set_type_decoder`، `close()`، `close_graceful()`
- `Notification`: ساختاری ڕاگەیاندنی نەرم، لەخۆی `pid`، `channel`، `payload` هەیە
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: پۆلی پەیوەندی نەرم و سنووردار بنەڕەتی سیگنامە، پشتگیری `with_conn`، `with_tx`، `idle_count()`، `total_count()`، `is_closed()`، `close()` و جێبەجێکردنی `Executor`
- `Executor`، `Tx`، `QueryResult`، `Row`: جێبەجێکەری `Executor` تەنها پێویستە `query` و `simple_query` دابین بکات، `query_one` و `exec` لەسەر بنەمای `query` جێبەجێکردنی بنەڕەتی دابین دەکەن

### کڕیاری هاوتای بەردەوامیی بەرز و جۆرەکانی هەڵە

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: بە `node : Config` قەالبی ڕێکخستنی یەک نۆد دووبارە بەکار دەهێنرێت، و لەگەڵ کۆمەڵەی نۆدە هاوتاکان و پارامەتەرەکانی دواخستن و هاوسەنگی، لەلایەن [peer](https://github.com/anydb-run/api/tree/main/peer) ڕێک دەخرێت
- `PeerClient`: `connect(conf)`، `with_peer(conf, f)`، `read_only()`، `exec`، `query`، `query_one`، `query_scalar`، `simple_query`، `with_tx`، `ping()`، `active_peer()`، `is_closed()`، `reconnect()`، `close()`
- `ReadOnly`: بۆ ڕێڕەوی تەنها-خوێندنەوە `Executor` جێبەجێ دەکات و `query_scalar` دابین دەکات، بۆ ئەوەی لۆجیکی ذخیرە بگوازێتەوە بۆ نۆدەی لێکۆڵینەوەی هاوتاکان یان هەمان نموونەی سەرەکی
- `PgError`: `Transport(String)`، `Protocol(String)`، `Auth(String)`، `Server(@pg_proto.ServerError)`، `Decode(String)`، `Timeout`، `Closed`؛ مێتۆدەکانی `is_transport()` و `message()` دابین دەکات

بۆ کۆدکردن و کۆدکردنەوەی پرۆتۆکۆلی ژێرەوە، بڕوانە [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## تاقیکردنەوەی کۆنتەینەری ناوخۆیی

لە دایرێکتۆرەکەدا ژینگەی تاقیکردنەوەی PostgreSQL بە SCRAM-SHA-256 بۆ دوو نۆد هەیە؛ بڕوانە [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). بە دانانی `ANYDB_LIVE_DOCKER=1` و جێبەجێکردنی `moon test --target native pg`، تاقیکردنەوەی یەکگرتووی کۆتایی-بە-کۆتایی بۆ داتابەسی ڕاستەقینە ئەنجام دەدرێت.
