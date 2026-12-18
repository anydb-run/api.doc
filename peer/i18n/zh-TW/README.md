# peer

適用於多對等節點的一般化高可用性連線管理程式庫，提供負載平衡策略選擇、指數退避冷卻熔斷、單飛重連合併、交錯對沖建立連線，以及冪等安全的故障切換。

適用於擁有多台對等 PostgreSQL、Valkey 或任意無狀態伺服端節點的場景，將連線管理與讀寫安全策略解耦：僅在呼叫方明確標示操作為冪等（`retry=true`）且失敗原因為傳輸層中斷時，才執行重連與重試，避免寫入指令被靜默重複執行。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/peer",
}
```

設定多對等節點清單、平滑加權輪詢策略與交錯對沖延遲：

```moonbit
// 解析對等節點字串（未明確指定埠時使用 default_port）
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

// 僅對只讀或冪等操作開啟 retry=true，允許斷線後切換至下一個對等節點重試
let val = mgr.run_with_retry(retry=true, is_net_err, c => fetch(c))
```

## 演算法與效能

- 負載平衡：`Order` 支援等權重且無冷卻節點時的快速路徑，直接跳過排序；`RoundRobin` 實作平滑加權輪詢與單節點常數快速路徑，依優先層級均勻分散高權重流量；`Random` 則基於非零權重累積進行取樣
- 指數退避冷卻：針對連續失敗的對等節點，以倍增的冷卻時間進行避讓，上限受 `max_cooldown_ms` 限制，重連成功後重置冷卻計數
- 交錯對沖建立連線：當 `hedge_ms` 為正值時，若主撥號超過對沖閾值仍未建立連線，即提前啟動備用節點競爭建立連線，率先成功者接管連線並取消較慢的分支
- 並發單飛重連：複用 [singleflight](https://github.com/anydb-run/api/tree/main/singleflight)，多個協程同時觸發斷線重連時自動合併為同一次建立連線

## 介面說明

### 節點解析與選擇策略

- `Peer(host, port, weight?, priority?)`、`Peer::parse(raw, default_port~, weight?, priority?)`、`Peer::parse_many(raws, default_port~, weight?, priority?)`：定義與批量解析對等節點，支援 IPv4、網域名稱及 `[IPv6]:port` 格式
- `Balance`：`Order`、`Random`、`RoundRobin`
- `PeerSet(peers, balance?, base_cooldown_ms?, max_cooldown_ms?)`：`select()`、`at(idx)` / `get(idx)`、`length()`、`mark_fail(idx)`、`mark_ok(idx)`

### 對沖建立連線與連線管理員

- `PeerConfig(peers, balance?, base_cooldown_ms?, max_cooldown_ms?, connect_timeout_ms?, hedge_ms?)`：對等節點集合與退避、對沖設定
- `dial_peer_set(set, connect_timeout_ms?, hedge_ms?, close_conn~, dial_fn)`：依 `PeerSet` 選擇序列發起順序或對沖並發撥號
- `PeerManager[C]`：`connect(conf, is_closed~, close_conn~, on_failover?, dial_fn)`、`acquire()`、`run_with_retry(retry~, is_transport_err, f)`、`reconnect()`、`active_peer()`、`is_closed()`、`close()`
- `PeerError`：`InvalidPeerConfig(String)`、`NoAvailablePeer(String)`、`PeerClosed`，提供 `message()` 方法

## 本機容器測試

可使用目錄內的容器設定模擬節點當機與即時切換，請參閱 [peer/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/peer/docker/docker-compose.yml)。
