# pg

ਸ਼ੁੱਧ MoonBit ਵਿੱਚ ਲਾਗੂ ਕੀਤਾ ਗਿਆ ਅਸਿੰਕਰੋਨਸ PostgreSQL ਕਲਾਇੰਟ, ਸਾਂਝੀ ਪਾਈਪਲਾਈਨ ਅਤੇ ਟਰਾਂਸਪੋਰਟ ਲੇਅਰ ਦੇ ਆਧਾਰ 'ਤੇ Native ਅਤੇ Cloudflare Workers `cloudflare:sockets` Wasm-GC ਟਾਰਗਟਾਂ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।

SCRAM-SHA-256 / MD5 / ਪਲੇਨਟੈਕਸਟ ਪ੍ਰਮਾਣੀਕਰਣ, Direct TLS ਅਤੇ StartTLS ਅੱਪਗ੍ਰੇਡ, ਕਨਕਰੰਟ ਪਾਈਪਲਾਈਨ ਬੇਨਤੀਆਂ, `with_tx` ਵਿਸ਼ੇਸ਼ ਸਵੈਚਾਲਿਤ ਰੋਲਬੈਕ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ, `@lru.Lru` 'ਤੇ ਆਧਾਰਿਤ ਸਮਰੱਥਾ-ਬੱਧ ਪ੍ਰੀਕੰਪਾਈਲਡ ਸਟੇਟਮੈਂਟ ਕੈਸ਼, ਸਿੰਗਲ-ਰਾਊਂਡਟ੍ਰਿਪ ਕੈਸ਼-ਮਿਸ ਪ੍ਰੀਕੰਪਾਈਲਡ ਕੋਏਲੇਸਿੰਗ, `LISTEN` / `NOTIFY` ਅਸਿੰਕਰੋਨਸ ਨੋਟੀਫਿਕੇਸ਼ਨ ਚੈਨਲ, ਬਾਊਂਡਡ ਕਨੈਕਸ਼ਨ ਪੂਲ (`Pool`) ਅਤੇ ਮਲਟੀ-ਪੀਅਰ ਫੇਲਓਵਰ ਅਤੇ ਹੈਜਿੰਗ ਕਨੈਕਸ਼ਨ ਸਥਾਪਨਾ (`PeerClient` ਅਤੇ `ReadOnly`) ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਸ਼ਾਮਲ ਕਰੋ:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

ਕਨੈਕਸ਼ਨ ਸਟ੍ਰਿੰਗ ਰਾਹੀਂ ਸਟੈਂਡਅਲੋਨ PostgreSQL ਨਾਲ ਕਨੈਕਟ ਕਰਕੇ ਕਨਕਰੰਟ ਕੁਏਰੀਆਂ ਅਤੇ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ ਚਲਾਓ:

```moonbit
// URI ਰਾਹੀਂ ਕਾਨਫਿਗ ਬਣਾਓ ਅਤੇ with_client ਨਾਲ ਸਵੈਚਾਲਿਤ ਤੌਰ 'ਤੇ ਬੰਦ ਹੋਣ ਦਾ ਪ੍ਰਬੰਧ ਕਰੋ
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // ਇੱਕੋ ਕਨੈਕਸ਼ਨ ਅੰਦਰ ਕਨਕਰੰਟ ਪਾਈਪਲਾਈਨ ਮੁੜ-ਵਰਤੋਂ ਅਤੇ ਪ੍ਰੀਕੰਪਾਈਲਡ ਕੈਸ਼ ਹਿੱਟ
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // ਵਿਸ਼ੇਸ਼ ਟ੍ਰਾਂਜ਼ੈਕਸ਼ਨ: ਫੰਕਸ਼ਨ ਵਿੱਚ ਗਲਤੀ ਆਉਣ ਜਾਂ ਅਸਿੰਕਰੋਨਸ ਕੈਂਸਲੇਸ਼ਨ ਹੋਣ 'ਤੇ protect_from_cancel ਰਾਹੀਂ ROLLBACK ਭੇਜਦਾ ਹੈ
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

ਮਲਟੀ-ਪੀਅਰ PostgreSQL ਨੋਡਾਂ ਲਈ ਹਾਈ-ਅਵੇਲੇਬਿਲਿਟੀ ਰੂਟਿੰਗ ਅਤੇ ਰੀਡ-ਓਨਲੀ ਰੀਟ੍ਰਾਈ ਚਾਲੂ ਕਰੋ:

```moonbit
// ਕੌਮਾ-ਵੱਖਰੇ ਮਲਟੀ-ਨੋਡ ਕਨੈਕਸ਼ਨ ਸਟ੍ਰਿੰਗ ਦੀ ਪਾਰਸਿੰਗ ਅਤੇ ਹੈਜਡ ਕਨੈਕਸ਼ਨ ਸਥਾਪਨਾ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() Executor ਇੰਟਰਫੇਸ ਨੂੰ ਲਪੇਟਦਾ ਹੈ, ਟਰਾਂਸਪੋਰਟ ਡਿਸਕਨੈਕਟ ਹੋਣ 'ਤੇ ਫੇਲਓਵਰ ਅਤੇ ਸੁਰੱਖਿਅਤ ਰੀਟ੍ਰਾਈ ਕਰਦਾ ਹੈ
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // ਰਾਈਟ ਕੁਏਰੀ ਡਿਸਕਨੈਕਟ ਹੋਣ ਤੋਂ ਬਾਦ ਚੁੱਪ-ਚਾਪ ਦੁਬਾਰਾ ਨਹੀਂ ਚਲਾਈ ਜਾਂਦੀ
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## ਪ੍ਰਿਫਾਰਮੈਂਸ ਔਪਟੀਮਾਈਜ਼ੇਸ਼ਨ ਡਿਜ਼ਾਈਨ

- ਸਾਂਝਾ [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ਫੁੱਲ-ਡੁਪਲੈਕਸ ਮਾਈਕ੍ਰੋ-ਬੈਚ ਮਰਜ਼ (`auto_pipeline` ਡਿਫਾਲਟ 'ਤੇ ਚਾਲੂ ਹੈ, `auto_pipeline` ਅਤੇ `auto_pipeline_limit` ਰਾਹੀਂ ਅਨੁਕੂਲਿਤ ਜਾਂ ਬੰਦ ਕਰਨਾ ਸੰਭਵ ਹੈ): ਇੱਕੋ ਕਨੈਕਸ਼ਨ 'ਤੇ ਸਿਮਗਤੀ ਅਨੁਰੋਧ ਸਕੈਡੂਲਿੰਗ ਸਲਾਈਸ ਮਾਈਕ੍ਰੋ-ਬੈਚ ਲੇਖ ਮਰਜ਼ ਰਾਹੀਂ ਭੇਜੇ ਜਾਂਦੇ ਹਨ, ਜਵਾਬ Leader-Follower ਰਿਡਿੰਗ ਕੋਰੋਟੀਨ ਵਿੱਚ ਲਾਈਨ-ਸੀਕਵੈਂਸ ਅਨੁਸਾਰ ਸਹੀ ਥਾਂ 'ਤੇ ਆਉਂਦੇ ਹਨ
- ਬੇਹ-ਬੈਂਡ ਪੁੱਛ-ਤਾਕ ਟਾਲਾ ਤੇ ਨਿਰੀਖਣ: `Client` ਹੈਂਡਸ਼ੇਕ ਪਹੇਲੀ ਵਿੱਚ `BackendKeyData` ਦਰਜ ਕਰਦੀ ਹੈ, `cancel_query()` ਰਾਹੀਂ `CancelRequest` ਭੇਜ ਕੇ ਸਰਵਰ-ਸਾਈਡ ਦੇ ਧੀਮੇ ਪੁੱਛ-ਤਾਕ ਨੂੰ ਰੋਕਿਆ ਜਾ ਸਕਦਾ ਹੈ, `cancel_on_timeout` ਨਿਰਧਾਰਤ-ਸਮੇਂ ਟਾਲਾ ਤੇ `on_query` ਹੁੱਕ ਰਾਹੀਂ SQL ਸਮਾਂ-ਖਰਚ ਦਰਜ ਕਰਨਾ ਸੰਭਵ ਹੈ
- `COPY` ਸਟ੍ਰੀਮਿੰਗ ਆਧਾ-ਨਿਕਾਸ: ਵਿਅਕਤੀਗਤ ਚੈਨਲ ਦੇ ਜ਼ਰੀਓਂ ਸਿੰਕ੍ਰੋਨਸ `copy_in` ਬੈਚ ਲੇਖ ਤੇ `copy_out` ਫਰੇਮ-ਦਰ-ਫਰੇਮ ਕਾਲਬੈਕ ਨਿਕਾਸ ਦਾ ਸਮਰਥਨ, ਸੀਮਿਤ ਕਨੈਕਸ਼ਨ ਪੂਲ `Pool` ਨਾਲ ਸਿਮਗਤੀ ਟਰਾਂਜੈਕਸ਼ਨ ਆਇੋਲਨ
- `@lru.Lru` ਪ੍ਰੀ-ਕੰਪਾਈਲਡ ਸਟੇਟਮੈਂਟ ਕੈਸ਼, ਬਾਈਨਰੀ ਨਤੀਜਾ ਕਾਲਮ ਡੀਕੋਡਿੰਗ ਤੇ ਸਿੰਗਲ-ਫਲਾਈਟ ਡੀ-ਡੁਪਲੀਕੇਸ਼ਨ: ਸਮਾਨ-ਰੂਪ SQL ਟੀਚੇ OID ਅਨੁਸਾਰ ਫਲਾਂਕਸ਼ ਕੈਸ਼ ਕੀਤੇ ਪ੍ਰੀ-ਕੰਪਾਈਲਡ ਹੈਂਡਲ; ਪਹਿਲੀ ਵਾਰ ਕ੍ਰਿਏਟ ਕਰਕੇ ਕੈਸ਼ ਵਿੱਚ ਡਾਲੀ ਵਾਰ `@pg_proto.supports_binary_result` 'ਤੇ ਅਧਾਰਤ `result_formats` ਪਹਿਲਾਂ ਤੋਂ ਗਣਨਾ ਕੀਤੇ ਜਾਂਦੇ ਹਨ, ਕੈਸ਼ ਹਿੱਟ ਵਾਰ ਚਲਾਉਣ 'ਤੇ ਨੇਟਿਵ ਬਾਈਨਰੀ ਡੀਕੋਡਿੰਗ ਸਮਰਥਾ ਵਾਲੇ ਕਾਲਮਾਂ ਲਈ ਬਾਈਨਰੀ ਨਤੀਜਾ ਫਾਰਮੈਟ ਮੰਗਿਆ ਜਾਂਦਾ ਹੈ ਜਦਕਿ ਕਸਟਮ `type_map` ਜਾਂ ਡੇਟ-ਟਾਈਮ ਕਾਲਮਾਂ ਲਈ ਟੈਕਸਟ ਫਾਰਮੈਟ ਬਣਾਈ ਰੱਖਿਆ ਜਾਂਦਾ ਹੈ; ਸਿਮਗਤੀ ਕੋਲਡ-ਸਟਾਰਟ 'ਤੇ ਇੱਕੋ SQL ਲਈ `@rt.Waiter` ਰਾਹੀਂ ਪ੍ਰੀ-ਕੰਪਾਈਲਡ ਅਨੁਰੋਧ ਮਰਜ਼ ਕੀਤੇ ਜਾਂਦੇ ਹਨ; ਕੈਸ਼ ਏਵਿਕਟਸ਼ਨ ਵਾਰ `Close(S)` ਸੰਦੇਸ਼ ਨਵੇਂ ਸਟੇਟਮੈਂਟ ਦੇ ਇੱਕ-ਗਠਾਰ-ਕੋਲ-ਪਿੰਗ ਵਿੱਚ ਮੇਲ ਕੇ ਭੇਜਿਆ ਜਾਂਦਾ ਹੈ
- ਟਰਾਂਜੈਕਸ਼ਨ ਸਥਿਤੀ ਸੁਰੱਖਿਆ: `with_tx` ਦੇ ਬਾਹਰ ਕੋਈ ਨਾ-ਢੱਕਿਆ `BEGIN`, `COMMIT`, `ROLLBACK` ਭੇਜਣਾ ਰੋਕਿਆ ਜਾਂਦਾ ਹੈ; `with_tx` ਦੇ ਅੰਦਰ ਕੋਈ ਐਕਸੈਪਸ਼ਨ ਜਾਂ ਬਾਹਰੀ `@rt.race` ਟਾਲਾ ਹੋਣ 'ਤੇ, ਕੈਂਸਲ-ਅਸੰਭਵ ਖੇਤਰ ਵਿੱਚੋਂ `ROLLBACK` ਵਾਪਸ ਭੇਜਿਆ ਜਾਂਦਾ ਹੈ

## ਇੰਟਰਫੇਸ ਵੇਰਣਾਨ

### ਸੰਰਚਨਾ ਤੇ ਸਿੰਗਲ-ਮੈਸ਼ੀਨ ਕਲਾਇੰਟ

- `Config::from_url(url)`: `postgres://` / `postgresql://` ਕਨੈਕਸ਼ਨ ਡਿੰਗ ਪਰਸਿੰਗ, `sslmode` ਦਾ ਸਮਰਥਨ (`prefer` / `allow` `tls_optional` ਸੈੱਟ ਕਰਦੇ ਹਨ, ਸਰਵਰ TLS ਨਕਾਰੇ ਤਾਂ ਪਲੇਨ-ਟੈਕਸਟ 'ਤੇ ਵਾਪਸ; `require` / `verify-*` TLS ਲਾਜ਼ਮੀ ਮੰਗਦੇ ਹਨ), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ਤੇ `auto_pipeline`; `Config` ਵਿੱਚ ਵਾਧੂ `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ਤੇ `dialer` ਸੰਰਚਨਾ ਦਾ ਸਮਰਥਨ ਹੈ
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: ਅਸਿੰਕ੍ਰੋਨਸ ਨੋਟੀਫਿਕੇਸ਼ਨ ਢਾਂਚਾ, ਜਿੱਥੇ `pid`, `channel`, `payload` ਸ਼ਾਮਲ ਹਨ
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ਸੀਗਨਲ-ਅਧਾਰਿਤ ਸੀਮਿਤ ਅਸਿੰਕ੍ਰੋਨਸ ਕਨੈਕਸ਼ਨ ਪੂਲ, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ਦਾ ਸਮਰਥਨ ਤੇ `Executor` ਜਾਰੀ
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor` ਦੇ ਲਾਗੂ ਕਰਨ ਵਾਲੇ ਨੂੰ ਸਿਰਫ਼ `query` ਅਤੇ `simple_query` ਪ੍ਰਦਾਨ ਕਰਨਾ ਚਾਹੀਦਾ ਹੈ; `query_one` ਅਤੇ `exec` ਦੇ ਡਿਫੌਲਟ ਲਾਗੂ `query` ਦੇ ਆਧਾਰ ਤੇ ਪ੍ਰਦਾਨ ਕੀਤੇ ਜਾਂਦੇ ਹਨ

### ਉੱਚ-ਉਪਲਬਧਤਾ ਸਮ-ਪੱਧਰੀ ਕਲਾਇੰਟ ਅਤੇ ਤਰੁੱਟੀ ਕਿਸਮਾਂ

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：`node : Config` ਰਾਹੀਂ ਸਿੰਗਲ-ਨੋਡ ਕਨਫਿਗੁਰੇਸ਼ਨ ਟੈਂਪਲੇਟ ਦਾ ਮੁੜ-ਉਪਯੋਗ ਕਰਦਾ ਹੈ, ਅਤੇ ਸਮ-ਪੱਧਰੀ ਨੋਡ ਸੈੱਟ ਨੂੰ ਰਿਟ੍ਰਾਅਲ ਅਤੇ ਹੈਜਿੰਗ ਪੈਰਾਮੀਟਰਾਂ ਨਾਲ ਜੋੜ ਕੇ [peer](https://github.com/anydb-run/api/tree/main/peer) ਦੁਆਰਾ ਸ਼ੈਡਿਊਲ ਕੀਤਾ ਜਾਂਦਾ ਹੈ
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：ਕੇਵਲ-ਪੜ੍ਹਨ ਰੂਟਿੰਗ ਲਈ `Executor` ਲਾਗੂ ਕਰਦਾ ਹੈ ਅਤੇ `query_scalar` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ, ਤਾਂ ਜੋ ਰਿਪੋਜ਼ਿਟਰੀ ਲੋਜਿਕ ਸਮ-ਪੱਧਰੀ ਸਲੇਵ ਨੋਡ ਜਾਂ ਉਸੇ ਮੁੱਖ ਇੰਸਟਾਂਸ ਵਿੱਚ ਬਦਲ ਸਕੇ
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`，`is_transport()` ਅਤੇ `message()` ਵਿਧੀਆਂ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ

ਥਲ-ਪੱਧਰੀ ਪ੍ਰੋਟੋਕੋਲ ਦੇ ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ ਲਈ [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) ਵੇਖੋ।

## ਸਥਾਨਕ ਕੰਟੇਨਰ ਟੈਸਟਿੰਗ

ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਦੋ-ਨੋਡ PostgreSQL SCRAM-SHA-256 ਟੈਸਟ ਵਾਤਾਵਰਣ ਸ਼ਾਮਲ ਹੈ; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) ਵੇਖੋ। `ANYDB_LIVE_DOCKER=1` ਸੈੱਟ ਕਰਕੇ `moon test --target native pg` ਚਲਾਓ, ਤਾਂ ਜੋ ਅਸਲ ਡਾਟਾਬੇਸ ਦੇ ਸਿਰੇ-ਤੋਂ-ਸਿਰੇ ਇੰਟੀਗ੍ਰੇਸ਼ਨ ਟੈਸਟ ਚਲਾਏ ਜਾ ਸਕਣ।
