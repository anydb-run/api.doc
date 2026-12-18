# pg

ಸಂಪೂ

SCRAM-SHA-256 / MD5 / ಸಾಮಾನ್ಯ ಪಠ್ಯ ಪ್ರಮಾಣೀಕರಣ, Direct TLS ಮತ್ತು StartTLS ಅಪ್‌ಗ್ರೇಡ್, ಸಮಕಾಲಿಕ ಪೈಪ್‌ಲೈನ್ ಅನುರೋಧಗಳು, `with_tx` ವಿಶೇಷ ಸ್ವಯಂಚಾಲಿತ ರೋಲ್‌ಬ್ಯಾಕ್ ವಹಿವಾಟುಗಳು, `@lru.Lru` ಆಧಾರಿತ ನಿಗದಿತ ಸಾಮರ್ಥ್ಯದ ಪೂರ್ವ-ಸಿದ್ಧೀಕರಿಸಿದ SQL ಸ್ಟೇಟ್‌ಮೆಂಟ್ ಕ್ಯಾಶ್, ಒಂದೇ-ಹೋಗಿ-ಬರುವ ಪ್ರಕ್ರಿಯೆಯಲ್ಲಿ ಕ್ಯಾಶ್ ಮಿಸ್‌ಗಳ ಪೂರ್ವ-ಸಿದ್ಧೀಕರಿಸಿದ SQLಗಳ ವಿಲೀನ, `LISTEN` / `NOTIFY` ಅಸಮಕಾಲಿಕ ಅಧಿಸೂಚನಾ ಚಾನೆಲ್‌ಗಳು, ಮಿತಿತ ಸಂಪರ್ಕ ಪೂಲ್ (`Pool`), ಹಾಗೂ ಹಲವು ಪಿಯರ್ ಎಂಡ್‌ಪಾಯಿಂಟ್‌ಗಳ ಫಾಲ್‌ಓವರ್ ಮತ್ತು ಸಮಕಾಲಿಕ ಸಂಪರ್ಕ ನಿರ್ಮಾಣ (`PeerClient` ಮತ್ತು `ReadOnly`) ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ.

## ಬಳಕೆ ಉದಾಹರಣೆ

`moon.pkg` ನಲ್ಲಿ ಆಮದು ಮಾಡಿಕೊಳ್ಳಿ:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

ಸಂಪರ್ಕ ಸ್ಟ್ರಿಂಗ್ ಮೂಲಕ ಏಕ-ನೋಡ್ PostgreSQL ಗೆ ಸಂಪರ್ಕಿಸಿ ಸಮಕಾಲಿಕ ಕ್ವೆರಿಗಳು ಮತ್ತು ವಹಿವಾಟುಗಳನ್ನು ನಿರ್ವಹಿಸಿ:

```moonbit
// URI ಮೂಲಕ ಕಾನ್ಫಿಗರೇಶನ್ ನಿರ್ಮಿಸಿ ಮತ್ತು with_client ಮೂಲಕ ಸ್ವಯಂಚಾಲಿತವಾಗಿ ಮುಚ್ಚುವಿಕೆಯನ್ನು ನಿರ್ವಹಿಸಲಾಗುತ್ತದೆ
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // ಒಂದೇ ಸಂಪರ್ಕದೊಳಗೆ ಸಮಕಾಲಿಕ ಪೈಪ್‌ಲೈನ್ ಮರುಬಳಕೆ ಮತ್ತು ಪೂರ್ವ-ಸಿದ್ಧೀಕರಿಸಿದ SQL ಕ್ಯಾಶ್ ಹಿಟ್
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // ವಿಶೇಷ ವಹಿವಾಟು: ಫಂಕ್ಷನ್ ದೋಷವನ್ನು ಎಸೆಯುವಾಗ ಅಥವಾ ಅಸಮಕ
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

ಹಲವಾರು ಪೀರ್ PostgreSQL ನೋಡ್‌ಗಳಿಗೆ ಹೈ-ಅವೇಲೆಬಿಲಿಟಿ ಡಿಸ್ಟ್ರಿಬ್ಯೂಷನ್ ಮತ್ತು ರೀಡ್-ಆನ್ಲಿ ರಿಟ್ರೈ ಸಕ್ರಿಯಗೊಳಿಸಲು:

```moonbit
// ಕಾಮಾ-ವಿಭಜಿತ ಬಹು-ನೋಡ್ ಕನೆಕ್ಷನ್ ಸ್ಟ್ರಿಂಗ್ ಪಾರ್ಸಿಂಗ್ ಮತ್ತು ಹೆಡ್ಜ್‌ಡ್ ಕನೆಕ್ಷನ್ ಸ್ಥಾಪನೆ ಬೆಂಬಲಿಸುತ್ತದೆ
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() ಎಂಬುದು Executor ಇಂಟರ್‌ಫೇಸ್ ಅನ್ನು ಇನ್‌ಕ್ಲೂಡ್ ಮಾಡಿದೆ; ಟ್ರಾನ್ಸ್‌ಮಿಶನ್ ಕಟ್ ಆದಾಗ ಫೇಲ್‌ಓವರ್ ಮಾಡಿ ಸುರಕ್ಷಿತವಾಗಿ ರಿಟ್ರೈ ಮಾಡುತ್ತದೆ
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // ರೈಟ್ ಕ್ವೆರಿ ಕನೆಕ್ಷನ್ ಕಟ್ ಆದ ನಂತರ ಸಿಲ್ಯೆಂಟ್ಲಿ ರಿಪ್ಲೇ ಮಾಡಲಾಗುವುದಿಲ್ಲ
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## ಕಾರ್ಯಕ್ಷಮತೆ ಆಪ್ಟಿಮೈಸೇಶನ್ ವಿನ್ಯಾಸ

- ಹಂಚಿಕೊಂಡ [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` ಫುಲ್-ಡುಪ್ಲೆಕ್ಸ್ ಮೈಕ್ರೋ-ಬ್ಯಾಚ್ ಮರ್ಜ್ (`auto_pipeline` ಡಿಫಾಲ್ಟ್ ಆಕ್ಟಿವ್, `auto_pipeline` ಮತ್ತು `auto_pipeline_limit` ಮೂಲಕ ಆರ್ಡ್ಡ್ ಅಥವಾ ಡಿಸೇಬಲ್ ಮಾಡಬಹುದು): ಒಂದೇ ಕನೆಕ್ಷನ್‌ನ ಸಮುದಾಯಿಕ ಪ್ರತ್ಯಯೋಗಗಳು ಶೆಡ್ಯೂಲ್‌ಡಿಂಗ್ ಸ್ಲೈಸ್ ಮೈಕ್ರೋ-ಬ್ಯಾಚ್ ರೈಟ್ ಮರ್ಜ್ ಮೂಲಕ ಕಳುಹಿಸಲಾಗುತ್ತದೆ, ಪ್ರತಿಕ್ರಿಯೆಗಳು Leader-Follower ರೀಡ್ ಕೋರೂಟಿನ್‌ನಲ್ಲಿ ಲೀನ್ ಆರ್ಡರ್‌ನಲ್ಲಿ ಸರಿಯಾದ ಸ್ಥಾನಕ್ಕೆ ಮರಳುತ್ತವೆ
- ಔಟ್-ಆಫ್-ಬ್ಯಾಂಡ್ ಕ್ವೆರಿ ಕ್ಯಾನ್ಸಲೇಶನ್ ಮತ್ತು ಓಬ್ಸರ್ವಬಿಲಿಟಿ: `Client` ಹ್ಯಾಂಡ್‌ಶೇಕ್ ಹಂತದಲ್ಲಿ `BackendKeyData` ಅನ್ನು ದಾಖಲಿಸುತ್ತದೆ, `cancel_query()` ಮೂಲಕ `CancelRequest` ಕಳುಹಿಸಿ ಸರ್ವರ್‌ದ ಸ್ಲೋ ಕ್ವೆರಿಯನ್ನು ನಿಲ್ಲಿಸಬಹುದು; `cancel_on_timeout` ಟೈಮರ್-ಬೇಸ್ಡ್ ಕ್ಯಾನ್ಸಲೇಶನ್ ಮತ್ತು `on_query` ಹುಕ್ ಮೂಲಕ SQL ಟೈಮಿಂಗ್ ದಾಖಲಿಸಬಹುದು
- `COPY` ಸ್ಟ್ರೀಮಿಂಗ್ ಆಮದು ಮತ್ತು ರಫ್ತು: ಏಕಸ್ವಾಮ್ಯ ಚಾನಲ್ ಸಿಂಕ್ರೊನೈಜೇಶನ್ ಮೂಲಕ `copy_in` ಬೃಹತ್ ಬರೆಯುವಿಕೆ ಮತ್ತು `copy_out` ಪ್ರತಿ ಫ್ರೇಮ್‌ನ ಕಾಲ್‌ಬ್ಯಾಕ್ ಔಟ್‌ಪುಟ್ ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ, ಸೀಮಿತ ಸಂಪರ್ಕ ಪೂಲ್ `Pool` ನೊಂದಿಗೆ ಸಮಾನಾಂತರ ವಹಿವಾಟುಗಳನ್ನು ಪ್ರತ್ಯೇಕಿಸುತ್ತದೆ
- `@lru.Lru` ಪೂರ್ವಸಂಕಲಿತ ಹೇಳಿಕೆ ಕ್ಯಾಶೆ, ಬೈನರಿ ಫಲಿತಾಂಶ ಕಾಲಮ್ ಡಿಕೋಡಿಂಗ್ ಮತ್ತು ಸಿಂಗಲ್‌ಫ್ಲೈಟ್ ಮೂಲಕ ನಕಲು ತಡೆ: ಒಂದೇ ಆಕಾರದ SQL ಅನ್ನು ಪ್ಯಾರಾಮೀಟರ್ OID ಆಧರಿಸಿ ವಿಭಜಿಸಿ, ಪೂರ್ವಸಂಕಲಿತ ಹ್ಯಾಂಡಲ್‌ಗಳನ್ನು ಕ್ಯಾಶೆ ಮಾಡುತ್ತದೆ; ಮೊದಲ ಬಾರಿ ಕ್ಯಾಶೆ ನಮೂದನ್ನು ನಿರ್ಮಿಸಿ ಸೇರಿಸುವಾಗ `@pg_proto.supports_binary_result` ಆಧರಿಸಿ `result_formats` ಅನ್ನು ಪೂರ್ವಗಾಣಿಸುತ್ತದೆ; ಕ್ಯಾಶೆ ಹಿಟ್‌ನಲ್ಲಿ ಕಾರ್ಯಗತಗೊಳಿಸುವಾಗ ಸ್ಥಳೀಯ ಬೈನರಿ ಡಿಕೋಡಿಂಗ್ ಸಾಮರ್ಥ್ಯವಿರುವ ಕಾಲಮ್‌ಗಳಿಗೆ ಬೈನರಿ ಫಲಿತಾಂಶ ಸ್ವರೂಪವನ್ನು ವಿನಂತಿಸುತ್ತದೆ ಮತ್ತು ಕಸ್ಟಮ್ `type_map` ಅಥವಾ ದಿನಾಂಕ-ಸಮಯದ ಕಾಲಮ್‌ಗಳಿಗೆ ಪಠ್ಯ ಸ್ವರೂಪವನ್ನು ಉಳಿಸಿಕೊಳ್ಳುತ್ತದೆ; ಒಂದೇ SQL ನ ಸಮಾನಾಂತರ ಕೋಲ್ಡ್ ಸ್ಟಾರ್ಟ್‌ಗಳಲ್ಲಿ `@rt.Waiter` ಮೂಲಕ ಪೂರ್ವಸಂಕಲನ ವಿನಂತಿಗಳನ್ನು ಒಂದುಗೂಡಿಸುತ್ತದೆ; ಕ್ಯಾಶೆಯಿಂದ ನಮೂದು ತೆಗೆದುಹಾಕುವಾಗ `Close(S)` ಸಂದೇಶವನ್ನು ಹೊಸ ಹೇಳಿಕೆಯ ಏಕ ರೌಂಡ್ ಟ್ರಿಪ್‌ನೊಂದಿಗೆ ವಿಲೀನಗೊಳಿಸುತ್ತದೆ
- ವಹಿವಾಟು ಸ್ಥಿತಿ ರಕ್ಷಣೆ: `with_tx` ಹೊರಗೆ ನೇರ `BEGIN`、`COMMIT`、`ROLLBACK` ಕಳುಹಿಸುವುದನ್ನು ತಡೆಯುತ್ತದೆ; `with_tx` ಒಳಗೆ ವಿನಾಯಿತಿ ಸಂಭವಿಸಿದಾಗ ಅಥವಾ ಹೊರಗಿನ `@rt.race` ರದ್ದುಗೊಳಿಸಿದಾಗ, ರದ್ದುಗೊಳಿಸಲಾಗದ ವಿಭಾಗದಲ್ಲಿ `ROLLBACK` ಅನ್ನು ಹಿಂತಿರುಗಿ ಕಳುಹಿಸುತ್ತದೆ

## ಇಂಟರ್ಫೇಸ್ ವಿವರಣೆ

### ಕಾನ್ಫಿಗರೇಶನ್ ಮತ್ತು ಏಕೈಕ ಕ್ಲೈಂಟ್

- `Config::from_url(url)`: `postgres://` / `postgresql://` ಸಂಪರ್ಕ ಸ್ಟ್ರಿಂಗ್ ವಿಶ್ಲೇಷಣೆ, `sslmode` (`prefer` / `allow` `tls_optional` ಅನ್ನು ಹೊಂದಿಸುತ್ತವೆ, ಸರ್ವರ್ TLS ಅನ್ನು ನಿರಾಕರಿಸಿದಾಗ ಪ್ಲೇನ್‌ಟೆಕ್ಸ್ಟ್‌ಗೆ ಹಿಂಪಡೆಯುತ್ತದೆ; `require` / `verify-*` TLS ಅನ್ನು ಕಡಿಮೆ ಮಾಡುತ್ತವೆ), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout` ಮತ್ತು `auto_pipeline` ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ; `Config` ಹೆಚ್ಚುವರಿಯಾಗಿ `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity` ಮತ್ತು `dialer` ಕಾನ್ಫಿಗರೇಶನ್‌ಗಳನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: `pid`, `channel`, `payload` ಅನ್ನು ಒಳಗೊಂಡಿರುವ ಅಸಮಕಾಲಿಕ ಅಧಿಸೂಚನೆ ಸ್ಟ್ರಕ್ಟ್
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: ಸೆಮಾಫೋರ್ ಆಧಾರಿತ ಸೀಮಿತ ಅಸಮಕಾಲಿಕ ಸಂಪರ್ಕ ಪೂಲ್, `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()` ಅನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ ಮತ್ತು `Executor` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸುತ್ತದೆ
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` ಅನುಷ್ಠಾನಗಾರರು `query` ಮತ್ತು `simple_query` ಅನ್ನು ಮಾತ್ರ ಒದಗಿಸಿದರೆ ಸಾಕು; `query_one` ಮತ್ತು `exec` ಗಳಿಗೆ `query` ಆಧಾರಿತ ಡೀಫಾಲ್ಟ್ ಅನುಷ್ಠಾನಗಳು ಒದಗಿಸಲ್ಪಡುತ್ತವೆ

### ಉನ್ನತ ಲಭ್ಯತೆಯ ಸಮಾನ ಕ್ಲೈಂಟ್‌ಗಳು ಮತ್ತು ದೋಷದ ವಿಧಗಳು

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: `node : Config` ಮೂಲಕ ಏಕ-ನೋಡ್ ಕಾನ್ಫಿಗರೇಶನ್ ಟೆಂಪ್ಲೇಟ್ ಅನ್ನು ಮರುಬಳಕೆ ಮಾಡಿ, ಸಮಾನ ನೋಡ್‌ಗಳ ಸಮೂಹ ಮತ್ತು ಬ್ಯಾಕಾಫ್, ಹೆಡ್ಜಿಂಗ್ ಪ್ಯಾರಾಮೀಟರ್‌ಗಳೊಂದಿಗೆ ಸಂಯೋಜಿಸಿ [peer](https://github.com/anydb-run/api/tree/main/peer) ಮೂಲಕ ಶೆಡ್ಯೂಲ್ ಮಾಡಲಾಗುತ್ತದೆ
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: ಓದುವಿಕೆ-ಮಾತ್ರ ರೂಟಿಂಗ್‌ಗಾಗಿ `Executor` ಅನ್ನು ಅನುಷ್ಠಾನಗೊಳಿಸಿ `query_scalar` ಅನ್ನು ಒದಗಿಸುತ್ತದೆ; ರೆಪೊಸಿಟರಿ ಲಾಜಿಕ್‌ನಲ್ಲಿ ಸಮಾನ ಸ್ಲೇವ್ ನೋಡ್ ಅಥವಾ ಅದೇ ಮಾಸ್ಟರ್ ಇನ್‌ಸ್ಟಾನ್ಸ್‌ಗೆ ಸ್ವಿಚ್ ಮಾಡಲು ಬಳಸ
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed` ಒಳಗೊಂಡಿದೆ, `is_transport()` ಮತ್ತು `message()` ವಿಧಾನಗಳನ್ನು ಒದಗಿಸುತ್ತದೆ

ಅಡಿಪಾಯ ಪ್ರೋಟೋಕಾಲ್ ಎನ್‌ಕೋಡಿಂಗ್ ಮತ್ತು ಡಿಕೋಡಿಂಗ್‌ಗೆ [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) ನೋಡಿ.

## ಸ್ಥಳೀಯ ಕಂಟೇನರ್ ಪರೀಕ್ಷೆ

ಈ ನಿರ್ದೇಶನದಲ್ಲಿ ಎರಡು-ನೋಡ್ PostgreSQL SCRAM-SHA-256 ಪರೀಕ್ಷಾ ಪರಿಸರವಿದೆ; [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml) ನೋಡಿ. `ANYDB_LIVE_DOCKER=1` ಅನ್ನು ಸೆಟ್ ಮಾಡಿ `moon test --target native pg` ಅನ್ನು ರನ್ ಮಾಡಿದರೆ ನಿಜವಾದ ಡೇಟಾಬೇಸ್ ಎಂಡ್-ಟು-ಎಂಡ್ ಏಕೀಕರಣ ಪರೀಕ್ಷೆಗಳನ್ನು ನಿರ್ವಹಿಸಬಹುದು.
