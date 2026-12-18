# peer

面向多对等端的通用高可用连接管理库，提供负载均衡策略选择、指数退避冷却熔断、单飞重连合并、交错对冲建连以及幂等安全的故障切换。

适用于拥有多台对等 PostgreSQL、Valkey 或任意无状态服务端节点的场景，将连接管理与读写安全策略解耦：仅在调用方显式标明操作幂等（`retry=true`）且失败原因为传输层断开时执行重连与重试，避免写入指令被静默重放。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/peer",
}
```

配置多对等端列表、平滑加权轮询策略与交错对冲延迟：

```moonbit
// 解析对等端字符串（未显式指定端口时使用 default_port）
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

// 仅只读或幂等操作开启 retry=true，允许断线后切换到下一对等端重试
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## 算法与性能

- 负载均衡：`Order` 支持等权重且无冷却节点时的快速路径跳过排序；`RoundRobin` 实现平滑加权轮询与单节点常量快路径，按优先层级均匀分散高权重流量；`Random` 基于非零权重累积采样
- 指数退避冷却：对连续失败的对等端按翻倍增长的冷却时间避让，上限受 `max_cooldown_ms` 限制，重连成功后重置冷却计数
- 交错对冲建连：当 `hedge_ms` 为正时，主拨号超过对冲阈值仍未建连即提前拉起备用节点竞争建连，率先成功者接管连接并取消慢分支
- 并发单飞重连：复用 [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)，多个协程同时触发断线重连时自动合并为同一次建连

## 接口说明

### 节点解析与选择策略

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：定义与批量解析对等节点，支持 IPv4、域名及 `[IPv6]:port` 格式
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### 对冲建连与连接管理器

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：对等端集合与退避、对冲配置
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：按 `PeerSet` 选择序列发起顺序或对冲并发拨号
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，提供 `message()` 方法

## 本地容器测试

可使用目录内的容器配置模拟节点宕机与实时切换，见 [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)。
