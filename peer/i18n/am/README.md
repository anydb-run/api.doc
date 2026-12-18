# peer

ለብዛት peer የሚያገለግል ጠቅላላ high-availability connection management ማኝጣ፣ load-balancing strategy selection፣ exponential backoff cooldown circuit-breaking፣ single-flight reconnection merging፣ interleaved hedged dialing እና idempotent-safe failover ይሰጣል።

ለብዛት peer PostgreSQL፣ Valkey ወይም ማንኛውንም stateless server ኖድ ያላቸው ሁኔታ ይሻል፣ connection management ከ read/write safety strategy ጋር ይለያል፡ ብቻ caller እንግዲኝነቱን በግልጽ ገልጥቶ (`retry=true`) እና የጉድያ ምክንኑ transport-layer disconnection ቢሆን reconnection እና retry ይከናወናል፣ write commands በዕረፍት re-executed መሆኑን ይከላከላል።

## የጠቀሙበት ምሳሌ

በ `moon.pkg` ውስጥ ያስገባ፦

```moonbit
import {
  "anydb/api/peer",
}
```

የብዛት peer ሠሌዳ፣ smooth weighted round-robin strategy እና interleaved hedging delay አቀርብ፦

```moonbit
// peer string መተርጎም (port በእጅ በግልጽ ገልጥቶ ከሆን default_port ይጠቀማል)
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

// ብቻ read-only ወይም idempotent operation retry=true ይከፈታል፣ ከdisconnection በኋላ ወደ ቀጣይ peer ለመቀያሻር እና retry ለማድረግ ይፈቅዳል
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Algorithms እና Performance

- Load-balancing፡ `Order` ማዕሚ (equal weight) እና ከcooldown ኖድ ከጦረበላይ fast-path sort skip ይደግፋል፤ `RoundRobin` smooth weighted round-robin እና single-node constant fast-path ያከናወናል፣ በpriority level ላይ high-weight traffic በእኩል ይተኛል፤ `Random` በ non-zero weight cumulative sampling ላይ ያለመነጫ ነው
- Exponential backoff cooldown፡ ለበኩፋተኛ ጉድያ ያለ peer በማባዝብ የcooldown ጊዜ ይከላከላል፣ ከ `max_cooldown_ms` በላይ አይሄድም፣ reconnection ተሳክቶ ከጫላ cooldown counter ይቀላቀላል
- Interleaved hedged dialing፡ `hedge_ms` ፖዘቲቭ ከሆነ፣ primary dial ከ hedge threshold በላይ ውጤት ከገኘ backup node ቀድሞ በcompetition dial ይነቃል፣ ቀድሞ ያሳካው connection ይቀበላል እና slow branch ይጠፋል
- Concurrent single-flight reconnection፡ [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) ያጠቀማል፣ ብዛት coroutines በአንድ ጊዜ disconnection reconnection ሲነቁ በራስ-ሰር ለአንድ dial ይጠቃለላል

## API Description

### የኖድ ማቅረጽ እና የምርጫ ስትራቴጂ

- `Peer(host, port, weight?, priority?)`፣ `Peer::parse(raw, default_port~, weight?, priority?)`፣ `Peer::parse_many(raws, default_port~, weight?, priority?)`፡ peer ኖድ መገልጽ እና batch parsing፣ IPv4፣ domain name እና `[IPv6]:port` format ይደግፋል
- `Balance`፡ `Order`፣ `Random`፣ `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`፡ `select()`፣ `at(idx)` / `get(idx)`፣ `length()`፣ `mark_fail(idx)`፣ `mark_ok(idx)`

### የሄጅ ግንኙነት ማቋቋሚያ እና የግንኙነት ማናጃ

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`፡ peer set እና backoff, hedge configuration
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`፡ በ `PeerSet` selection sequence የተደገፈ sequential ወይም hedged concurrent dialing ይጠቀማል
- `PeerManager[C]`፡ `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`፣ `acquire()`፣ `run_with_retry(retry~, is_transport_err, f)`፣ `reconnect()`፣ `active_peer()`፣ `is_closed()`፣ `close()`
- `PeerError`፡ `InvalidPeerConfig(String)`፣ `NoAvailablePeer(String)`፣ `PeerClosed`፣ `message()` method ይሰጣል

## የባች መከታተን ምርመራ

Directory-internal container configuration በመጠቀም node crash እና real-time failover ማስመልከት ይቻላል፣ ለ [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml) ይመልከቱ።
