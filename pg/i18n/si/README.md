# pg

පිරිමහා MoonBit මගින් සාදන අසිංක්‍රීය PostgreSQL ක්ලයන්ට් එකක්, සමපාදන පයිප්පය සහ සම්ප්‍රේෂණ මට්ටම මත Native සහ Cloudflare Workers `cloudflare:sockets` Wasm-GC ඉලක්ක සපෝර්ට් කරයි.

SCRAM-SHA-256 / MD5 / සර්ව පෙළ අනන්‍යතාව, Direct TLS සහ StartTLS අදියර ඉහළ, සමාන්තර පයිප්ප ඉල්ලීම්, `with_tx` අවප්‍රමාණ ස්වයං-ප්‍රතිවලය ඉදිරිගතීන්, `@lru.Lru` මත පදනම්ව සර්විකිත ප්‍රි-කම්පයිර්ඩ් ස්ටේට්මේන්ට් කැශ්, තනි ගමන් කැශ් අසාර්ථකතාවේ ප්‍රි-කම්පයිර්ඩ් එකතු කිරීම, `LISTEN` / `NOTIFY` අසිංක්‍රීය විදේශිත මාර්ග, සීමිත සම්බන්ධතා ආස්ථානය (`Pool`), සහ බහු-සමානක අර්ධය-ආන්තිකනය සහ වියර්-හැග් සම්බන්ධන (`PeerClient` සහ `ReadOnly`) සපෝර්ට් කරයි.

## භාවිතා උදාහරණ

`moon.pkg` හි අඩංගු කිරීම:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

සම්බන්ධතා දාමය හරහා තනි-යන්ත්‍ර PostgreSQL එක සමඟ සම්බන්ධ වී සමාන්තර ප්‍රශ්න සහ ඉදිරිගතීන් ක්‍රියාත්මක කිරීම:

```moonbit
// URI මගින් වින්‍යාසය ගොඩනගා with_client ආධාරයෙන් ස්වයංක්‍රීයව පවතිතාවය අවසන් කිරීම
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // එකම සම්බන්ධතාවය තුළ සමාන්තර පයිප්ප පුනර්භාවිතය සහ ප්‍රි-කම්පයිර්ඩ් කැශ් අඩි ගැනීම
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // අවප්‍රමාණ ඉදිරිගතීන්: ෆංක්‍ෂන් දෝෂයක් නිපාතනය කිරීම හෝ අසිංක්‍රීය අවහිරීම සම්පත් වන විට protect_from_cancel හරහා ROLLBACK යවයි
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

බහු-සමානක PostgreSQL නෝඩ් සඳහා ඉහළ අත්‍යවශ්‍යතා මාර්ගය සහ කියැවීම-පමණකිම පුනරාවර්තනය සක්‍රීය කිරීම:

```moonbit
// කොමාවෙන් වෙන් කළ බහු-නෝඩ් සම්බන්ධතා දාම පුර්පුරකරණය සහ වියර්-හැග් සම්බන්ධන සපෝර්ට්
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor අතුරු-වෘත්තය ව්‍යාජ්‍ය කරයි, සම්ප්‍රේෂණය විච්ඡේදනය වන විට අර්ධය-ආන්තිකනය සහ ආරක්‍ෂිත පුනරාවර්තනය
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // ලියන ප්‍රශ්න සම්බන්ධතාවය විච්ඡේදනය වනුයානින් මන්දාකාරීනව පුනරාවර්තනය නොවේ
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## කාර්ය සාධන ඉක්මන් කිරීම සැලසුම්කරණය

- සමපාදන [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` සම්පූර්ණ ද්වි-සේවා මයික්‍රෝ-අඛණ්ඩ එකතු කිරීම (`auto_pipeline` මූලිකව සක්‍රීය, `auto_pipeline` සහ `auto_pipeline_limit` හරහා වෙනස් කිරීම හෝ අවහිර කිරීමට ඉඩ දේ): එකම සම්බන්ධතාවය මත සමාන්තර ඉල්ලීම් ගොඩනැගුම් කැඩික් මයික්‍රෝ-අඛණ්ඩ ලියන එකතු කිරීම හරහා යැවේ, ප්‍රතිචාර Leader-Follower කියවන සංයෝජකය තුළ රේඛා අනුපිළිවෙලින් යළි පිහිටුවයි
- වෙනම මාර්ගයේ ප්‍රශ්න අවහිරය සහ නිරීක්ෂණතාව: `Client` අත්-සම්බන්ධ අදියරේදී `BackendKeyData` තහවුරු කරයි, `cancel_query()` හරහා `CancelRequest` යවා යන්ත්‍රපෙළ දුර්වල ප්‍රශ්න අවහිර කළ හැක, `cancel_on_timeout` කාල-සීමිත අවහිරය සහ `on_query` හුක් මගින් SQL කාල-පරිමාණය තහවුරු කිරීම සපෝර්ට්
- `COPY` ද්‍රව ප්‍රවාහය ඇදීම/නිර්ගතය: අවප්‍රමාණ මාර්ගය හරහා සමකාලීනව `copy_in` සමූහ ලියවීම සහ `copy_out` රාමු-ප්‍රතිචාර ආපසු-දැක්වුම සපෝර්ට්, සීමිත සම්බන්ධතා ආස්ථානය `Pool` සමඟ සමාන්තර ඉදිරිගතීන් වෙන් කිරීම
- `@lru.Lru` ප්‍රි-කම්පයිර්ඩ් ස්ටේට්මේන්ට් කැශ්, ද්විතීයක ප්‍රතිචාර තීරු විච්ඡේදනය සහ තනි-ගමන් පුනරාවර්තන ඉවත් කිරීම: එකම ආකාරයේ SQL පරාමිතී OID අනුව කැශ් ක්ෂේත්‍රවල ප්‍රි-කම්පයිර්ඩ් හැන්ඩ්ල් සුරැකේ; ප්‍රථමව කැශ් අතට එක් වන විට `@pg_proto.supports_binary_result` මත `result_formats` පූර්ව-ගණනය, කැශ් අඩි ගැනීමේදී ද්විතීයක විච්ඡේදන හැකියාව ඇති තීරු සඳහා ද්විතීයක ප්‍රතිචාර ආකාරය ඉල්ලා ඇතත් අභ්‍යන්තර `type_map` හෝ දින-කාල තීරු සඳහා පෙළ ආකාරය ආරක්‍ෂිතයි; සමාන්තර චිල්ඩ් සටර්ට් එකම SQL සඳහා `@rt.Waiter` හරහා ප්‍රි-කම්පයිර්ඩ් ඉල්ලීම් එකතු කරයි; කැශ් ඉවත් වන විට `Close(S)` පණිවිඩය නව ස්ටේට්මේන්ට් තනි ගමනට එකතු කරයි
- ඉදිරිගතීන් තත්ත්ව ආරක්‍ෂාව: `with_tx` පිටතදී රත්තරං `BEGIN`, `COMMIT`, `ROLLBACK` යවනවා නවතා දැමයි; `with_tx` ඇතුළත දෝෂයක් හෝ පිටත `@rt.race` අවහිරීමක් සම්පත් වන විට, අ-අවහිර කලාපයේදී `ROLLBACK` ආපසු යවයි

## අතුරු-වෘත්ත විස්තරය

### වින්‍යාසය සහ තනි-යන්ත්‍ර ක්ලයන්ට්

- `Config::from_url(url)`: `postgres://` / `postgresql://` සම්බන්ධතා දාම පුර්පුරකරණය, `sslmode` (`prefer` / `allow` සඳහා `tls_optional` සකසයි, සේවකයා TLS ප්‍රතික්ෂේප කිරීමේදී සර්ව පෙළට ආපසු; `require` / `verify-*` TLS අවශ්‍යයි), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` සහ `auto_pipeline` සපෝර්ට්; `Config` අදිටනව `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` සහ `dialer` වින්‍යාස සපෝර්ට්
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: අසිංක්‍රීය විදේශිත ව්‍යුහය, `pid`, `channel`, `payload` ඇතුළත්
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: සිග්නල්-පදනම් සීමිත අසිංක්‍රීය සම්බන්ධතා ආස්ථානය, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` සපෝර්ට් සහ `Executor` ක්‍රියාත්මකයි
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor` ක්‍රියාත්මක කරන්නන් `query` සහ `simple_query` පමණක් සපයන අවශ්‍ය වන අතර, `query_one` සහ `exec` යනු `query` මත පදනම්ව ඩිෆෝල්ට් ක්‍රියාකාරීත්වයන් සපයයි

### ඉහළ ලබාගත හැකි සමපාත පාරිභෝගිකයා සහ දෝෂ වර්ග

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：`node : Config` හරහා එක-නෝඩ් වින්‍යාස ආකෘතිය නැවත භාවිතා කර, සමපාත නෝඩ් සමූහය සහ ප්‍රමාදකරණ, ආරක්ෂක පරාමිති සමඟ [peer](https://github.com/anydb-run/api/tree/main/peer) මඟින් ක්‍රමලේඛනය කරයි
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：වාචන-මාත්‍ර පුඟල සඳහා `Executor` ක්‍රියාත්මක කර `query_scalar` සපයයි; ගබඩා තර්කයට සමපාත උප නෝඩ් හෝ එකම ප්‍රධාන උදාහරණයට මාරු වීමට ඉඩ සලසයි
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed` විවිධ වර්ග, `is_transport()` සහ `message()` ක්‍රම සපයයි

පහළ මට්ටම් ප්‍රොටෝකෝල කේතකරණ/විකේතකරණ සඳහා [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) බලන්න.

## ස්ථානීය පාත්‍ර පරීක්ෂණ

දෘශ්‍යමාන ආයතනය තුළ නෝඩ් දෙකක PostgreSQL SCRAM-SHA-256 පරීක්ෂණ පරිසරයක් ඇතුළත් වේ; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) බලන්න. `ANYDB_LIVE_DOCKER=1` සකසා `moon test --target native pg` ධාවනය කිරීමෙන් සැබෑ දත්ත සමුදායේ අන්ත-අන්ත ඒකාබද්ධ පරීක්ෂණ ක්‍රියාත්මක කළ හැක.
