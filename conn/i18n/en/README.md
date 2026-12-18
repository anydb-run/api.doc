# conn

A low-level connection engine shared across PostgreSQL and Valkey, providing a full-duplex micro-batch coalescing Leader-Follower pipeline, a per-key single-flight cached connection pool, and a bounded semaphore connection pool.

Consolidates full-duplex socket read/write, asynchronous write coalescing, `@rt.pause()` batch flushing, Leader-Follower response decode and dispatch, concurrent cancellation skipping, and exclusive transaction gating into a single package, allowing upper-layer protocol clients to focus on frame parsing and the semantic layer. The underlying sliding streaming read buffer `ReadBuf` is in [buf](https://github.com/anydb-run/api/tree/main/buf).

## Usage example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/conn",
}
```

Builds a generic full-duplex pipeline on top of the transport layer and protocol codec adapters, and reuses connections in the pool by node address:

```moonbit
// Adapts request and response frame stream protocols via Codec
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// Full-duplex concurrent execution with automatic micro-batch coalescing of adjacent request writes internally
let reply = pipe.execute(wire_bytes, req)

// Caches connections by address; concurrent first-time connections are automatically single-flight coalesced
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## Design and performance

- Micro-batch write coalescing: Under the write mutex, pending frames are cached first and the current microtask scheduling slice is yielded via `@rt.pause()`, so that messages submitted by concurrent coroutines in the same round are combined into a single write, bounded by `WRITE_COALESCE_LIMIT`, reducing system call and edge-runtime interaction round-trips
- Leader-Follower read convergence: At any given moment, only a single leader coroutine reads from the transport stream, delivering frames sequentially to the head-of-queue request or skipping already-cancelled ones; before completing or exiting, it wakes the next waiter, avoiding concurrent reader contention and pipeline misalignment
- Exclusive transaction gating: `with_exclusive` blocks subsequent ordinary concurrent requests until the transaction or batch operation converges, preventing writes from other coroutines from interleaving into the transaction stream.

## Interface reference

### Protocol Adapters and Full-Duplex Pipeline

- `Codec[Req, Resp]` and `StepResult[Resp]`: Decouples chunked binary input from request completion determination via `feed`, `step`, and `on_fatal`; `StepResult` includes `NeedMore`, `Done(Resp)`, and `Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`: Creates a full-duplex connection pipeline
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`: Submits a byte slice or writes directly into a shared `@buf.ByteBuf` and awaits the response
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`: Exclusive transaction gating, single-step pumping of push frames, and waiting for the write queue to become idle
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`: Pipeline state queries and failure convergence

### Connection Pools and Error Classification

- `Pool(is_closed~, close_conn~, closed_error~)`: A per-key single-flight reusable connection pool, providing `acquire(key, open)`, `get_if_live(key)`, `invalidate(key)`, `close_all()`, `is_closed()`, and `length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`: A semaphore-based bounded borrow/return connection pool, supporting return health checks along with `with_conn(f)`, `idle_count()`, `total_count()`, `is_closed()`, and `close()`
- `classify_error(err)` and `ErrKind` (`Closed`, `Timeout`, `Transport(String)`, `Other`): Classifies low-level errors into unified error categories

See [conn](https://github.com/anydb-run/api/tree/main/conn) for source code and tests.
