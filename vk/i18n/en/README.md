# vk

A pure MoonBit async Valkey / Redis client, supporting both Native and Cloudflare Workers `cloudflare:sockets` Wasm-GC targets.

Covers single-node direct connection (`Client`), symmetric multi-peer high availability (`PeerClient`), Valkey Cluster sharded clusters (`Cluster`), and Valkey Sentinel master-replica discovery (`Sentinel`), all unified under the `Executor` interface, with a typed command function library, `Script` caching, and full cursor scan helpers.

## Usage Examples

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/vk",
  "anydb/api/rt",
}
```

Single-node connection with concurrent pipelines, single-round-trip atomic transaction batching, and full hash table scan:

```moonbit
let conf = @vk.Config::from_url("valkey://:vkpass@127.0.0.1:6379/0")
@vk.with_client(conf, client => {
  // Issue requests concurrently on the same connection with micro-batch flushing
  let _ = @rt.all([
    () => @vk.set_ok(client, "k1", "v1"),
    () => @vk.set_ok(client, "k2", "v2"),
  ])

  // Complete MULTI ... EXEC batching in a single round trip
  let tx_replies = client.tx_batch([
    ["SET", "order:1", "paid"],
    ["INCR", "orders:total"],
  ])

  // Iterate HSCAN cursor batches to assemble the full mapping
  let fields = @vk.hscan_all(client, "profile:1")
  let _ = (tx_replies, fields)
})
```

Connect to a sharded cluster and aggregate reads in parallel across slots:

```moonbit
let cconf = @vk.ClusterConfig::from_seeds(["127.0.0.1:17001"])
@vk.with_cluster(cconf, cluster => {
  // Compute the hash slot to reach the target shard node directly and handle MOVED / single-round-trip ASKING redirects
  let _ = @vk.set_ok(cluster, "session:abc", "active")

  // Fans out execution in parallel by target shard node, then restores the caller's key order
  let values = cluster.mget(["key_a", "key_b", "key_c"])
  let _ = values
})
```

Connect to a Sentinel for master-replica discovery, role verification, and read-write separation:

```moonbit
let rw_conf = @vk.SentinelConfig::from_sentinels(
  ["127.0.0.1:26379"],
  master_name="mymaster",
  role=@vk.SentinelRole::Primary,
  node=@vk.Config("", password=Some("vkpass")),
)
@vk.with_sentinel(rw_conf, primary => {
  // Verify ROLE on connection; evict cached connections on primary demotion to READONLY without replaying write commands
  let _ = @vk.set_ok(primary, "cfg:ver", "2")
})
```

## Algorithms & Performance Optimizations

- Auto-pipeline is enabled by default: `auto_pipeline` defaults to `true`, and concurrent coroutine requests are merged via micro-batch writes through [conn](https://github.com/anydb-run/api/tree/main/conn) (can be disabled via configuration or URL `?auto_pipeline=false`); `auto_pipeline_enabled` and `flush_count` are exposed
- Unified binary-safe generic interface: command functions directly accept `&@vk_proto.ToArg` parameters and `ArrayView[K]` slices and decode and return using `T : @vk_proto.FromResp` (supporting direct mixing of `String`, `Bytes`, `BytesView`, integers, etc., without a separate redundant `*_bytes` command family), while also supporting Cluster binary key hashing, cross-node parallel batch reads, and `PubSub` binary subscription payloads
- Single-round-trip handshake: `Client::connect_with` combines `HELLO 3` and `SELECT` into a single round trip, falling back to `AUTH` + `CLIENT SETNAME` + `SELECT` for legacy servers
- Constant-time shard table and stale node cleanup: `Cluster` maintains a fixed-length integer slot mapping table `FixedArray[Int32]` and `@conn.Pool`; when parsing `CLUSTER SLOTS`, supports falling back to the Seed host address for an empty IP, and on topology refresh rebuilds the node index by active slots and cleans up connections to nodes that went offline; combined with `ClusterReadMode` (`PrimaryOnly` / `PreferReplica` / `ReplicaOnly`), sends `READONLY` for read-only commands to route to replicas, while also supporting same-slot atomic transactions `tx_batch_for_key`
- Single-round-trip `ASK` migration redirect and hash aggregation: when a temporary migration slot returns `ASK`, `[ASKING, cmd]` is issued within a single round trip; `mget`, `mget_bytes`, `pipeline_by_key`, and `pipeline_by_key_bytes` bucket by physical shard and execute in parallel via `@rt.map_concurrent`, falling back to per-key execution on migration splits while restoring the original key order
- Split-brain-proof sentinel failover and push awareness: locates nodes via `SENTINEL GET-MASTER-ADDR-BY-NAME` and `SENTINEL REPLICAS` with `ROLE` verification; `watch_failover` monitors the sentinel `+switch-master` event to invalidate cached connections to the old primary, with read-only safe commands and fully read-only pipelines retried with backoff

## Interface Description

### Client Modes and Unified Executor

- `Executor`: generic `cmd` and `pipeline` execution interface, with helper functions `cmd_as`, `with_client`, `with_peer`, `with_cluster`, `with_sentinel`
- `Client` / `Config` / `Tx`: single-connection client, `Config::default()` default node template, `with_tx` (sends `DISCARD` on error) and single-round-trip `tx_batch`, `auto_pipeline_enabled`, `flush_count`, `is_closed()`, asynchronous push queue `next_push` / `try_next_push`; `cmd` / `pipeline` reject `(P|S)SUBSCRIBE` / `(P|S)UNSUBSCRIBE` (use `PubSub`) and bare `MULTI` / `EXEC` / `DISCARD` (use `with_tx` / `tx_batch`), while session commands such as `AUTH` / `SELECT` / `WATCH` can be used on an exclusive `Client`
- `PeerClient` / `PeerConfig`: peer node failover and smooth weighted load balancing based on [peer](https://github.com/anydb-run/api/tree/main/peer), reuses the single-node connection template via `node : Config`, with built-in protocol control command guards to prevent polluting connection state
- `Cluster` / `ClusterConfig` / `ClusterReadMode`: configures node parameters via `node : Config`, providing `cmd_for_key`, `cmd_for_key_bytes`, `tx_batch_for_key`, `mget`, `mget_bytes`, `pipeline_by_key`, `pipeline_by_key_bytes`, `refresh_slots`, `slot_node`, `node_count`, `is_closed`
- `Sentinel` / `SentinelConfig` / `SentinelRole`: configures the data node template via `node : Config`, providing `active_addr`, `refresh`, `watch_failover`, `with_tx`, `tx_batch`, `is_closed`
- `PubSub` / `PubSubMessage`: dedicated subscription client providing text-based `subscribe` / `psubscribe` / `ssubscribe` / `unsubscribe` / `punsubscribe` / `sunsubscribe` commands and binary-safe `*_bytes` variants, with support for reconnecting and resubscribing after disconnection
- `VkError`: `Transport(String)`, `Protocol(String)`, `Server(String)`, `Decode(String)`, `Timeout`, `Closed`, with `is_transport()` and `message()` methods

### Strongly Typed Commands and Extension Utilities

- Generic command execution and type conversion: `cmd_as(exec, args)` directly executes the raw command and decodes the response into the target `FromResp` type
- Unified generic command library: String (including `set_ok` returning a boolean write confirmation, `set` supporting `GET` generic decoding, `get` / `getdel` / `mget` / `mset` / `incrby` / `decrby`), Hash, List, Set, Sorted Set, expiration, and general keyspace commands all support `&@vk_proto.ToArg` inputs and `FromResp` decoding by the caller's type (text and binary share the same set of functions)
- Streams and geospatial: `StreamEntry`, `xadd`, `xlen`, `xdel`, `xrange`, `xread`, `xgroup_create`, `xreadgroup`, `xack`, `geoadd`, `geodist`, `geopos`, `geosearch`
- `scan`, `hscan`, `sscan`, `zscan`, and `*_all`: automatically advance the generic cursor until full traversal is complete
- `Script` (`Script(code)` / `invoke(exec, keys?, args?, read_only?)`), `eval_script`, `evalsha`, `eval_ro`, `evalsha_ro`, `script_load`: caches `SHA-1` and falls back to reloading on `NOSCRIPT`

For low-level RESP3 / RESP2 encoding and decoding, see [vk_proto](https://github.com/anydb-run/api/tree/main/vk_proto).

## Local container testing

The directory contains a multi-service test topology configuration; see [vk/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/vk/docker/docker-compose.yml):

- The default configuration starts a symmetric high-availability Valkey setup
- Enable the `sentinel` profile to start a master-replica topology with Sentinel
- Enable the `cluster` profile to start a sharded cluster and complete slot allocation

Set `ANYDB_LIVE_DOCKER=1` and run `moon test --target native vk` to verify the live container scenario.
