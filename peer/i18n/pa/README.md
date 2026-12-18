# peer

ਬਹੁ-ਪੀਅਰ ਵਾਤਾਵਰਣਾਂ ਲਈ ਸਧਾਰਨ ਉੱਚ-ਉਪਲਬਧਤਾ ਕਨੈਕਸ਼ਨ ਪ੍ਰਬੰਧਨ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ ਲੋਡ-ਬੈਲੈਂਸਿੰਗ ਰਣਨੀਤੀ ਚੋਣ, ਘਾਤੀ ਵਿਲੰਬ-ਕੂਲਡਾਊਨ ਅਤੇ ਸਰਕਿਟ-ਬ੍ਰੇਕਿੰਗ, ਇਕੱਲੀ-ਫਲਾਈਟ ਰੀਕਨੈਕਸ਼ਨ ਅਤੇ ਮਰਜ਼, ਇੰਟਰਲੀਵਡ ਹੈਜ ਕਨੈਕਸ਼ਨ ਬਿਲਡਿੰਗ, ਅਤੇ ਆਇਡੈਂਟੈਂਪੋਟੈਂਟ-ਸੁਰੱਖਿਅਤ ਫੇਲਓਵਰ ਪ੍ਰਦਾਨ ਕਰਦੀ ਹੈ।

ਇਹ ਕਈ ਪੀਅਰ PostgreSQL, Valkey ਜਾਂ ਕਿਸੇ ਵੀ ਸਟੇਟਲੈੱਸ ਸਰਵਰ ਨੋਡ ਵਾਲੇ ਸੰਦਰਭਾਂ ਲਈ ਢੁਕਵਾਂ ਹੈ ਅਤੇ ਕਨੈਕਸ਼ਨ ਪ੍ਰਬੰਧਨ ਨੂੰ ਪੜ੍ਹਨ-ਲਿਖਣ ਸੁਰੱਖਿਆ ਰ

## ਵਰਤੋਂ ਉਦਾਹਰਣ

`moon.pkg` ਵਿੱਚ ਲਿਆਓ:

```moonbit
import {
  "anydb/api/peer",
}
```

ਮਲਟੀ-ਪੀਅਰ ਸੂਚੀ, ਸੁਵਿਆਸ਼ਤ ਭਾਰ-ਅਧਾਰਿਤ ਰਾਊਂਡ-ਰੋਬਿੰਨ ਰਣਨੀਤੀ ਅਤੇ ਕ੍ਰਮਬੱਧ ਹੈਜ ਲੇਟਿੰਗ ਸੈੱਟ ਕਰੋ:

```moonbit
// ਪੀਅਰ ਸਟ੍ਰਿੰਗ ਪਾਰਸ ਕਰੋ (ਜੇ ਪੋਰਟ ਸਪਸ਼ਟ ਤੌਰ 'ਤੇ ਨਾ ਦਿੱਤਾ ਗਿਆ ਹੋਵੇ ਤਾਂ default_port ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ)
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

// ਕੇਵਲ ਰੀਡ-ਓਨਲੀ ਜਾਂ ਆਇਡੈਂਟਿਪੋਟੈਂਟ ਓਪਰੇਸ਼ਨਾਂ ਲਈ retry=true ਚਾਲੂ ਕਰੋ, ਤਾਂ ਜੋ ਕਨੈਕਸ਼ਨ ਟੁੱਟਣ ਤੋਂ ਬਾਅਦ ਅਗਲੇ ਪੀਅਰ 'ਤੇ ਫਿਰ ਕੋਸ਼ਿਸ਼ ਕੀਤੀ ਜਾ ਸਕੇ
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## ਐਲਗੋਰਿਦਮ ਅਤੇ ਕਾਰਗੁਜ਼ਾਰੀ

- ਲੋਡ ਬੈਲੰਸਿੰਗ: `Order` ਸਮਾਨ ਭਾਰ ਅਤੇ ਕੋਲਡਡਾਊਨ ਨੋਡ ਨਾ ਹੋਣ ਵਾਲੇ ਸਥਿਤੀ ਵਿੱਚ ਤੇਜ਼ ਪਾਥ ਰਾਹੀਂ ਸਾਰਟਿੰਗ ਨੂੰ ਬਿਹਾਸ ਕਰਦਾ ਹੈ; `RoundRobin` ਸੁਵਿਆਸ਼ਤ ਭਾਰ-ਅਧਾਰਿਤ ਰਾਊਂਡ-ਰੋਬਿੰਨ ਅਤੇ ਇੱਕ-ਨੋਡ ਸਥਿਰ-ਤੱਠੀ ਤੇਜ਼ ਪਾਥ ਲਾਗੂ ਕਰਦਾ ਹੈ, ਪ੍ਰਾਥਮਿਕਤਾ ਪੱਧਰ ਅਨੁਸਾਰ ਉੱਚ-ਭਾਰ ਟ੍ਰੈਫਿਕ ਨੂੰ ਬਰਾਬਰ ਵੰਡਦਾ ਹੈ; `Random` ਗੈਰ-ਜ਼ੀਰੋ ਭਾਰਾਂ ਦੀ ਕਮਿਊਲੇਟਿਵ ਸੈਂਪਲਿੰਗ 'ਤੇ ਅਧਾਰਿਤ ਹੈ
- ਐਕਸਪੋਨੈਂਸ਼ੀਅਲ ਬੈਕਓਫ਼ ਕੂਲਡਾਊਨ: ਲਗਾਤਾਰ ਅਸਫਲ ਰਹਿਣ ਵਾਲੇ ਪੀਅਰਾਂ ਲਈ ਦੁੱਗਣਾ ਹੁੰਦੇ ਕੂਲਡਾਊਨ ਸਮੇਂ ਰਾਹੀਂ ਉਨ੍ਹਾਂ ਨੂੰ ਬਿਹਾਸ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਉੱਪਰਲੀ ਹੱਦ `max_cooldown_ms` ਦੁਆਰਾ ਸੀਮਿਤ ਹੈ, ਰੀਕਨੈਕਸ਼ਨ ਸਫਲ ਹੋਣ 'ਤੇ ਕੂਲਡਾਊਨ ਗਿਣਤੀ ਰੀਸੈੱਟ ਹੁੰਦੀ ਹੈ
- ਕ੍ਰਮਬੱਧ ਹੈਜ ਕਨੈਕਸ਼ਨ: ਜਦੋਂ `hedge_ms` ਧਨਾਤਮਕ ਹੋਵੇ, ਮੁੱਖ ਡਾਇਲ ਹੈਜ ਥ੍ਰੈਸ਼ਹੋਲਡ ਪਾਰ ਹੋਣ 'ਤੇ ਵੀ ਕਨੈਕਸ਼ਨ ਨਾ ਬਣੇ ਤਾਂ ਬੈਕਅੱਪ ਨੋਡ ਨੂੰ ਪਹਿਲਾਂ ਤੋਂ ਕਨੈਕਸ਼ਨ ਲਈ ਮੁਕਾਬਲੇ 'ਚ ਲਿਆਂਦਾ ਜਾਂਦਾ ਹੈ; ਪਹਿਲਾਂ ਸਫਲ ਹੋਣ ਵਾਲਾ ਕਨੈਕਸ਼ਨ ਸੰਭਾਲ ਲੈਂਦਾ ਹੈ
- ਸਮਕਾਲੀ ਸਿੰਗਲ-ਫਲਾਈਟ ਰੀਕਨੈਕਸ਼ਨ: [singleflight](https://github.com/anydb-run/api/tree/main/singleflight) ਨੂੰ ਮੁੜ ਵਰਤੋ, ਜਦੋਂ ਕਈ ਕੋਰੂਟੀਨ ਇੱਕੋ ਸਮੇਂ ਕਨੈਕਸ਼ਨ ਟੁੱਟਣ ਤੋਂ ਬਾਅਦ ਮੁੜ ਕਨੈਕਟ ਹੋਣ ਦੀ ਕਾਰਵਾਈ ਸ਼ੁਰੂ ਕਰਦੇ ਹਨ, ਤਾਂ ਉਹ ਆਪਣੇ ਆਪ ਇੱਕੋ ਕਨੈਕਸ਼ਨ-ਨਿਰਮਾਣ ਕਾਰਵਾਈ ਵਿੱਚ ਮਿਲ ਜਾਂਦੇ ਹਨ

## ਇੰਟਰਫੇਸ ਵਿਵਰਣ

### ਨੋਡ ਵਿਸ਼ਲੇਸ਼ਣ ਅਤੇ ਚੋਣ ਰਣਨੀਤੀ

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：ਸਮਤੁੱਲ ਨੋਡ ਪਰਿਭਾਸ਼ਿਤ ਕਰੋ ਅਤੇ ਬੈਚ ਵਿੱਚ ਵਿਸ਼ਲੇਸ਼ਣ ਕਰੋ, IPv4, ਡੋਮੇਨ ਨਾਮ ਅਤੇ `[IPv6]:port` ਫਾਰਮੈਟ ਦਾ ਸਮਰਥਨ ਕਰਦਾ ਹੈ
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### ਹੈਜ ਕਨੈਕਸ਼ਨ-ਨਿਰਮਾਣ ਅਤੇ ਕਨੈਕਸ਼ਨ ਪ੍ਰਬੰਧਕ

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：ਸਮਤੁੱਲ ਪਾਰਟੀਆਂ ਦਾ ਸਮੂਹ ਅਤੇ ਬੈਕਆਫ, ਹੈਜ ਕੌਨਫਿਗਰੇਸ਼ਨ
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：`PeerSet` ਦੇ ਚੋਣ ਕ੍ਰਮ ਅਨੁਸਾਰ ਕ੍ਰਮਵਾਰ ਜਾਂ ਹੈਜ ਸਮਕਾਲੀ ਡਾਇਲ ਸ਼ੁਰੂ ਕਰਦਾ ਹੈ
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，`message()` ਮੈਥਡ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ

## ਸਥਾਨਕ ਕੰਟੇਨਰ ਟੈਸਟਿੰਗ

ਡਾਇਰੈਕਟਰੀ ਵਿੱਚ ਮੌਜੂਦ ਕੰਟੇਨਰ ਕੌਨਫਿਗਰੇਸ਼ਨ ਦੀ ਵਰਤੋਂ ਕਰਕੇ ਨੋਡਾਂ ਦੇ ਬੰਦ ਹੋਣ ਅਤੇ ਵਾਸਤਵਿਕ ਸਮੇਂ ਵਿੱਚ ਸਵਿੱਚ ਹੋਣ ਦੀ ਨਕਲ ਕੀਤੀ ਜਾ ਸਕਦੀ ਹੈ, ਵੇਖੋ [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)。
