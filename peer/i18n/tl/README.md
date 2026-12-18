# peer

Isang pangkalahatang high-availability na library para sa pamamahala ng koneksyon sa pagitan ng maraming peer, na nag-aalok ng pagpili ng estratehiya sa load balancing, exponential backoff cooldown at circuit breaking, single-flight na reconnect at pag-merge, interleaved hedge connection setup, at idempotent-safe na failover.

Angkop para sa mga sitwasyong may maraming peer na PostgreSQL, Valkey, o anumang stateless na server node; inihihiwalay nito ang pamamahala ng koneksyon mula sa mga safety policy para sa read at write: isasagawa lamang ang reconnect at retry kapag hayagang tinukoy ng caller na idempotent ang operasyon (`retry=true`) at ang sanhi ng pagkabigo ay isang transport-layer disconnect, upang maiwasan ang tahimik na replay ng mga write command.

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/peer",
}
```

I-configure ang listahan ng mga peer, ang smooth weighted round-robin na estratehiya, at ang interleaved hedge delay:

```moonbit
// I-parse ang mga string ng peer (kung hindi hayagang tinukoy ang port, gagamitin ang `default_port`)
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

// Aktibahin ang `retry=true` para sa mga read-only o idempotent na operasyon lamang, upang payagan ang paglipat sa susunod na peer at muling pagsubok kapag naputol ang koneksyon
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## Mga algorithm at performance

- Load balancing: Sinusuportahan ng `Order` ang fast path na lumalaktaw sa pag-sort kapag magkakapareho ang weight at walang naka-cooldown na node; ipinapatupad ng `RoundRobin` ang smooth weighted round-robin at isang constant-time fast path para sa iisang node, na pantay na ipinamamahagi ang mataas na weight na traffic ayon sa priority level; ang `Random` ay nakabase sa non-zero weight cumulative sampling
- Exponential backoff cooldown: Iniiwasan ang mga peer na sunod-sunod na nabigo gamit ang doubling cooldown period, na may ceiling na `max_cooldown_ms`; kapag matagumpay na nakapag-reconnect, nire-reset ang cooldown counter
- Interleaved hedge connection setup: Kapag positibo ang `hedge_ms`, kung lumampas na sa hedge threshold ang primary dialer pero hindi pa rin nabubuo ang koneksyon, maagang ilulunsad ang backup node para makipagkumpetensya sa connection setup; ang unang matagumpay na node ang aako sa koneksyon at kakanselahin ang mabagal na branch
- Concurrent single-flight reconnect: Ginagamit muli ang [singleflight](https://github.com/anydb-run/api/tree/main/singleflight); kapag sabay-sabay na nag-trigger ng reconnect dahil sa disconnected connection ang maraming coroutine, awtomatikong pinagsasama sa iisang connection setup

## Mga paliwanag sa interface

### Mga estratehiya sa pag-parse at pagpili ng node

- `Peer(host, port, weight?, priority?)`, `Peer::parse(raw, default_port~, weight?, priority?)`, `Peer::parse_many(raws, default_port~, weight?, priority?)`: Pagtukdo at bulk parsing ng mga peer node, na sumusuporta sa format na IPv4, domain name, at `[IPv6]:port`
- `Balance`: `Order`, `Random`, `RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`: `select()`, `at(idx)` / `get(idx)`, `length()`, `mark_fail(idx)`, `mark_ok(idx)`

### Hedge connection setup at connection manager

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`: Set ng mga peer kasama ang mga configuration para sa backoff at hedge
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`: Nagsisimula ng sequential o hedge concurrent dialing ayon sa pagkakasunod-sunod ng pag
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，nagbibigay ng `message()` method

## Pagsusulit sa lokal na container

Maaaring gamitin ang mga container configuration sa loob ng direktoryo upang i-simulate ang node downtime at real-time na switchover, tingnan ang [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml).
