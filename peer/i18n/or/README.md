# peer

ବହୁ-ପିୟର୍ ପାଇଁ ସାଧାରଣ ଉଚ୍ଚ-ଉପଲବ୍ଧତା ସଂଯୋଗ ପରିଚାଳନା ଲାଇବ୍ରେରି, ଯାହା ଲୋଡ୍‌ବ୍ୟାଲାନ୍ସିଂ ରଣନୀତି ଚୟନ, ଏକ୍ସପୋନେନ୍ସିଆଲ୍ ବ୍ୟାକ୍‌ଅଫ୍ କୁଲ୍ଡାଉନ୍-ସର୍କିଟ୍‌ବ୍ରେକର, ସିଙ୍ଗଲ୍‌ଫ୍ଲା

ଏହା ଅନେକ ପିୟର PostgreSQL, Valkey କିମ୍ବା ଯେକୌଣସି ଅବସ୍ତାହୀନ ସର୍ଭର ନୋଡ୍ ଥିବା ପରିସ୍ଥିତି ପାଇଁ ଉପଯୁକ୍ତ, ଯାହା କନେକ୍ସନ୍ ପରିଚାଳନାକୁ ପଠନ-ଲେଖନ ସୁରକ୍ଷା ନୀତିଠାରୁ ଅଲ

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ import କରନ୍ତୁ :

```moonbit
import {
  "anydb/api/peer",
}
```

ବହୁ peer ତାଲିକା, smooth weighted round-robin strategy ଓ staggered hedge latency configure କରନ୍ତୁ :

```moonbit
// peer string parse କରାଯାଏ (port explicit ଭାବେ specify ନକଲେ default_port use ହୁଏ)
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

// କେବଳ read-only କିମ୍ବା idempotent operation ପାଇଁ retry=true ରଖନ୍ତୁ; disconnect ପରେ next peer କୁ switch କରି retry ହୋଇପାରେ
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## ଆଲଗୋରିଦମ୍ ଓ ପ୍ରଦର୍ଶନ

- Load balancing: `Order` ସମାନ weight ଏବଂ କୌଣସି cooldown node ନଥିଲେ fast path ରେ sort skip କରେ; `RoundRobin` smooth weighted round-robin ଓ single-node constant fast path implement କରେ, priority level ଅନୁଯାୟୀ high-weight traffic uniformly distribute କରେ; `Random` non-zero weight cumulative sampling ଉପରେ ଆଧାରିତ
- Exponential backoff cooldown: consecutive fail ହୋଇଥିବା peer ପାଇଁ cooldown time double ହୋଇ ବଢ଼େ, upper bound `max_cooldown_ms` ଦ୍ୱାରା limit, reconnect ସଫଳ ହେଲେ cooldown count reset
- Staggered hedge dialing: `hedge_ms` positive ଥିଲେ, primary dial hedge threshold ଅତିକ୍ରମ କରି connection establish ନହେଲେ backup node ଆଗରୁ start କରି competitive dialing କରାଯାଏ, ପ୍ରଥମେ ସଫଳ ହୋଇଥିବା branch connection adopt କରେ ଓ slow branch cancel କରେ
- Concurrent singleflight reconnect: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) reuse କରାଯାଏ, ବହୁ coroutine ଏକକାଳରେ disconnect reconnect trigger କଲେ ସ୍ୱତଃ single connection build ରେ merge ହୁଏ

## interface ବ୍ୟାଖ୍ୟା

### node parsing ଓ selection strategy

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: peer node define ଓ bulk parse, IPv4, domain ଓ `[IPv6]:port` format support
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### hedge dialing ଓ connection manager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: peer set ଓ backoff, hedge configuration
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: `PeerSet` selection sequence ଅନୁଯାୟୀ sequential କିମ୍ବା hedge concurrent dialing
- `PeerManager[C]`: `connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`, `acquire()`, `run_with_retry(retry~, is_transport_err, f)`, `reconnect()`, `active_peer()`, `is_closed()`, `close()`
- `PeerError`: `InvalidPeerConfig(String)`, `NoAvailablePeer(String)`, `PeerClosed`, `message()` method provide କରେ

## ସ୍ଥାନୀୟ କଣ୍ଟେନର ପରୀକ୍ଷା

Directory ର container config ବ୍ୟବହାର କରି node crash ଓ real-time switch simulate କରିପାରିବ, ଦେଖନ୍ତୁ [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)।
