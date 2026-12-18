# pg

Isang asynchronous na PostgreSQL client na purong ipinatupad sa MoonBit, na nakabase sa shared pipeline at transport layer na sumusuporta sa Native at Cloudflare Workers `cloudflare:sockets` Wasm-GC target.

Sinusuportahan ang SCRAM-SHA-256 / MD5 / plaintext authentication, Direct TLS at StartTLS upgrade, concurrent pipeline request, `with_tx` exclusive automatic rollback transaction, fixed-capacity precompiled statement cache na nakabase sa `@lru.Lru`, single-roundtrip merge para sa cache miss na precompile, `LISTEN` / `NOTIFY` asynchronous notification channel, bounded connection pool (`Pool`), at multi-peer failover at hedged connection (`PeerClient` at `ReadOnly`).

## Halimbawa ng Paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Kumonekta sa standalone na PostgreSQL gamit ang connection string at magsagawa ng concurrent query at transaction:

```moonbit
// Buuin ang configuration gamit ang URI at awtomatikong pangasiwaan ang pagpapaara sa pamamagitan ng with_client
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Concurrent pipeline reuse at precompiled cache hit sa iisang koneksyon
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exclusive transaction: kapag nag-throw ng error ang function o nakarating ng asynchronous cancellation, ipadala ang ROLLBACK gamit ang protect_from_cancel
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

I-enable ang high-availability routing at read-only retry para sa maraming peer na PostgreSQL node:

```moonbit
// Sinusuportahan ang parsing ng multi-node connection string na pinaghihiwalay ng kuwit at hedged connection
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // Ang read_only() ay nag-encapsulate ng Executor interface; kapag naputol ang transport, mag-failover at ligtas na mag-retry
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Ang write query ay hindi tahimik na uulitin pagkatapos mag-disconnect
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Disenyo ng Performance Optimization

- Shared [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` full-duplex micro-batch merge (naka-default ang `auto_pipeline` na naka-on, maaaring i-adjust o i-disable gamit ang `auto_pipeline` at `auto_pipeline_limit`): ang mga concurrent request sa iisang koneksyon ay isinusulat nang pinagsama ang micro-batch write sa pamamagitan ng scheduling shard, at ang mga response ay ibinabalik ayon sa line order sa Leader-Follower read coroutine
- Out-of-band query cancellation at observability: itinatala ng `Client` ang `BackendKeyData` sa handshake phase; maaaring ipadala ang `CancelRequest` gamit ang `cancel_query()` para itigil ang mahahabang query sa server. Sinusuportahan ang `cancel_on_timeout` para sa timed cancellation at `on_query` hook para itala ang SQL duration
- `COPY` streaming import at export: sa pamamagitan ng exclusive channel, sinusuportahan ang synchronized `copy_in` bulk write at `copy_out` per-frame callback output, kasama ang bounded connection pool `Pool` para ihiwalay ang concurrent transaction
- `@lru.Lru` precompiled statement cache, binary result column decoding, at single-flight deduplication: para sa mga SQL na may parehong hugis, pinapag-shard at ini-cache ang precompiled handle ayon sa parameter OID; kapag unang pumasok ang entry sa cache, kinakalkula nang maaga ang `result_formats` batay sa `@pg_proto.supports_binary_result`. Kapag tumama ang cache, hihilingin ang binary result format para sa mga column na may kakayahang mag-decode ng native binary, habang pananatilihin ang text format para sa custom `type_map` o date/time column. Kapag may concurrent cold start para sa parehong SQL, pinagsasama ang mga precompiled request gamit ang `@rt.Waiter`; kapag inaalis ang entry sa cache, pinagsasama ang `Close(S)` message sa isang round trip ng bagong statement
- Proteksyon sa estado ng transaction: pinipigilan ang pagpapadala ng hiwalay na `BEGIN`, `COMMIT`, o `ROLLBACK` sa labas ng `with_tx`; kapag may exception sa loob ng `with_tx` o may external cancellation mula sa `@rt.race`, magpapadala pabalik ng `ROLLBACK` sa non-cancellable region

## Paliwanag sa interface

### Konfigurasyon at single-machine client

- `Config::from_url(url)`: pag-parse ng `postgres://` / `postgresql://` connection string, sinusuportahan ang `sslmode` (itatakda ng `prefer` / `allow` ang `tls_optional`, kung tinanggihan ng server ang TLS, babalik sa plaintext; hihilingin ng `require` / `verify-*` ang TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout`, at `auto_pipeline`; sinusuportahan din ng `Config` ang `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity`, at `dialer` configuration
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: istruktura ng asynchronous notification, na naglalaman ng `pid`, `channel`, at `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: bounded asynchronous connection pool na nakabase sa semaphore, sinusuportahan ang `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`, at nagpapatupad ng `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: Kailangan lang ng implementer ng `Executor` na magbigay ng `query` at `simple_query`; ang `query_one` at `exec` ay may default na implementation batay sa `query`

### Mga high-availability na peer client at uri ng error

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: Gamit ang `node : Config`, muling ginagamit ang single-node config template, at isinasama ang peer node collection kasama ang mga backoff at hedging parameter, na pinapatakbo ng [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient`: `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly`: Nagpapatupad ng `Executor` para sa read-only routing at nagbibigay ng `query_scalar`, para sa paglipat ng repository logic sa peer replica node o parehong primary instance
- `PgError`: `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`; nagbibigay ng mga method na `is_transport()` at `message()`

Para sa encoding at decoding ng underlying protocol, tingnan ang [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto).

## Pagsusuri sa lokal na container

Kasama sa direktoryo ang isang two-node PostgreSQL SCRAM-SHA-256 test environment; tingnan ang [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Itakda ang `ANYDB_LIVE_DOCKER=1` at patakbuhin ang `moon test --target native pg` para isagawa ang end-to-end integration test gamit ang aktwal na database.
