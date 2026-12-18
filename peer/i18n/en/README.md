# peer

A general-purpose high-availability connection management library for multiple peers, offering load-balancing strategy selection, exponential backoff cooldown circuit breaking, singleflight reconnect coalescing, interleaved hedged connection establishment, and idempotent-safe failover.

Applicable to deployments with multiple peer PostgreSQL, Valkey, or any stateless server-side nodes, decoupling connection management from read/write safety policies: reconnection and retry are performed only when the caller explicitly marks the operation as idempotent (`retry=true`) and the failure cause is a transport-layer disconnection, preventing write commands from being silently replayed.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

Configure the multi-peer list, smooth weighted round-robin policy, and hedged dial delay:

```moonbit
// Parse a peer string (uses default_port when no port is explicitly specified)
let p1 = @peer.Peer::parse("10.0.0.1:6379", default_port=6379, weight=2)
let p2 = @peer.Peer::parse("10.0.0.2", default_port=6379, weight=1)

let conf = @peer.PeerConfig(
  [p1, p2],
  balance=@peer.Balance::RoundRobin,
  hedge_ms=50,
)
let mgr = @peer.PeerManager::connect(
  conf,
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  peer => open_backend(peer),
)
defer mgr.close()

// Enable retry=true only for read-only or idempotent operations, allowing failover to the next peer after a disconnection
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorithms and Performance

- Load balancing: `Order` provides a fast path that skips sorting when all weights are equal and no nodes are in cooldown; `RoundRobin` implements smooth weighted round-robin with a constant fast path for single-node scenarios, evenly distributing high-weight traffic across priority tiers; `Random` uses cumulative sampling over non-zero weights
- Exponential backoff cooldown: peers with consecutive failures are backed off with doubling cooldown intervals, capped by `max_cooldown_ms`; the cooldown counter is reset upon successful reconnection
- Interleaved hedged connections: when `hedge_ms` is positive, if the primary dial has not established a connection by the hedge threshold, a backup node is spun up early to race for the connection; the first to succeed takes over the connection and cancels the slower branch
- Concurrent singleflight reconnection: reuses [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) so that when multiple coroutines trigger a reconnection simultaneously, they are automatically coalesced into a single dial

## Interface Reference

### Node Parsing and Selection Policies

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: define and batch-parse peer nodes, supporting IPv4, domain names, and `[IPv6]:port` formats
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedged Dial and Connection Manager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: peer set and backoff/hedge configuration
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: initiate sequential or hedged concurrent dials following the `PeerSet` selection sequence
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, with a `message()` method

## Local Container Testing

You can use the container configuration in the directory to simulate node failures and real-time failover; see [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
