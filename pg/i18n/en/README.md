# pg

A pure MoonBit async PostgreSQL client, supporting both Native and Cloudflare Workers `cloudflare:sockets` Wasm-GC targets via a shared pipeline and transport layer.

Supports SCRAM-SHA-256 / MD5 / cleartext authentication, Direct TLS and StartTLS upgrades, concurrent pipelined requests, `with_tx` exclusive auto-rollback transactions, capacity-bounded prepared statement cache built on `@lru.Lru`, single-round-trip cache-miss prepared statement coalescing, `LISTEN` / `NOTIFY` async notification channels, a bounded connection pool (`Pool`), and multi-peer failover with hedged connection establishment (`PeerClient` and `ReadOnly`).

## Usage Examples

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

Connect to a standalone PostgreSQL instance via a connection string and run concurrent queries and transactions:

```moonbit
// Build config from a URI and let with_client manage automatic close
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // Concurrent pipeline reuse and prepared statement cache hits on the same connection
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // Exclusive transaction: ROLLBACK is sent via protect_from_cancel when the function panics or encounters async cancellation
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

Enable high-availability routing and read-only retry across multiple peer PostgreSQL nodes:

```moonbit
// Supports comma-separated multi-node connection string parsing and hedged connection establishment
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() wraps the Executor interface, failing over and safely retrying on transport disconnect
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // Write queries are not silently replayed after a disconnect
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## Performance Optimization Design

- The shared [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` provides full-duplex micro-batch coalescing (`auto_pipeline` is enabled by default; adjustable or disableable via `auto_pipeline` and `auto_pipeline_limit`): concurrent requests on the same connection are batched through scheduling slices for write coalescing, and responses are reassembled in wire order within the Leader-Follower reader coroutines
- Out-of-band query cancellation and observability: `Client` records `BackendKeyData` during the handshake; call `cancel_query()` to send a `CancelRequest` and abort slow server-side queries. Supports `cancel_on_timeout` for scheduled cancellation and `on_query` hooks to record SQL execution time
- `COPY` streaming import/export: synchronized over an exclusive channel, supporting `copy_in` batch writes and `copy_out` per-frame callback output, paired with the bounded `Pool` to isolate concurrent transactions
- `@lru.Lru` prepared statement caching, binary result column decoding, and single-flight deduplication: prepared statement handles for same-shaped SQL are cached in shards by parameter OID; when first creating the entry and adding it to the cache, `result_formats` is precomputed based on `@pg_proto.supports_binary_result`; on cache-hit execution, binary result format is requested for columns with native binary decoding capability while text format is retained for custom `type_map` or datetime columns; when the same SQL is concurrently cold-started, prepared requests are merged via `@rt.Waiter`; on cache eviction, the `Close(S)` message is merged into the new statement's single round-trip
- Transaction state protection: prevents bare `BEGIN`, `COMMIT`, or `ROLLBACK` outside `with_tx`; on exception or external `@rt.race` cancellation inside `with_tx`, `ROLLBACK` is issued within an uncancellable region

## API Reference

### Configuration & Single-Instance Client

- `Config::from_url(url)`: parses `postgres://` / `postgresql://` connection strings, supporting `sslmode` (`prefer` / `allow` set `tls_optional`, falling back to cleartext when the server rejects TLS; `require` / `verify-*` mandates TLS), `sslrootcert`, `sslnegotiation=direct`, `application_name`, `connect_timeout`, and `auto_pipeline`; `Config` additionally supports `cancel_on_timeout`, `on_query`, `query_timeout_ms`, `stmt_cache_capacity`, and `dialer` configuration
- `Client`: `connect(conf)`, `connect_with(tr, conf)`, `with_client(conf, f)`, `query`, `query_one`, `query_scalar`, `exec`, `simple_query`, `with_tx`, `ping()`, `copy_in`, `copy_out`, `backend_key`, `cancel_query`, `auto_pipeline_enabled`, `flush_count`, `is_idle()`, `is_closed()`, `in_transaction()`, `transaction_status()`, `server_parameter(name)`, `next_notification()`, `try_next_notification()`, `take_notices()`, `set_type_decoder`, `close()`, `close_graceful()`
- `Notification`: async notification struct containing `pid`, `channel`, and `payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`: semaphore-based bounded async connection pool, supporting `with_conn`, `with_tx`, `idle_count()`, `total_count()`, `is_closed()`, `close()`, and implementing `Executor`
- `Executor`, `Tx`, `QueryResult`, `Row`: `Executor` implementors need only provide `query` and `simple_query`; `query_one` and `exec` have default implementations built on `query`

### High-Availability Peer Client and Error Types

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`: reuses the single-node configuration template via `node : Config`, and combines the peer node set with backoff and hedging parameters to be scheduled by [peer](https://github.com/anydb-run/api/tree/main/peer)
- `PeerClient` : `connect(conf)`, `with_peer(conf, f)`, `read_only()`, `exec`, `query`, `query_one`, `query_scalar`, `simple_query`, `with_tx`, `ping()`, `active_peer()`, `is_closed()`, `reconnect()`, `close()`
- `ReadOnly` : Implements `Executor` for read-only routing and provides `query_scalar`, enabling repository logic to switch to peer replicas or the same primary instance
- `PgError` : `Transport(String)`, `Protocol(String)`, `Auth(String)`, `Server(@pg_proto.ServerError)`, `Decode(String)`, `Timeout`, `Closed`, with `is_transport()` and `message()` methods

See [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto) for low-level protocol encoding and decoding.

## Local Container Testing

The directory includes a two-node PostgreSQL SCRAM-SHA-256 test environment; see [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml). Set `ANYDB_LIVE_DOCKER=1` and run `moon test --target native pg` to execute end-to-end integration tests against a real database.
