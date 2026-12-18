# pg

以純 MoonBit 實作的非同步 PostgreSQL 客戶端，基於共享管線與傳輸層支援 Native 與 Cloudflare Workers `cloudflare:sockets` Wasm-GC 目標。

支援 SCRAM-SHA-256 / MD5 / 純文字認證、Direct TLS 與 StartTLS 升級、並發管線請求、`with_tx` 獨佔自動回滾事務、基於 `@lru.Lru` 的定容預編譯語句快取、單趟往返快取未命中預編譯合併、`LISTEN` / `NOTIFY` 非同步通知通道、有界連接池（`Pool`）以及多對等端故障轉移與對衝建連（`PeerClient` 與 `ReadOnly`）。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/rt",
}
```

透過連接字串連接單機 PostgreSQL 並執行並發查詢與事務：

```moonbit
// 透過 URI 建立組態，並利用 with_client 自動管理關閉
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // 同一連接內並發管線複用與預編譯快取命中
  let (u1, u2) = @rt.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // 獨佔事務：當函數拋出錯誤或遭遇非同步取消時，透過 protect_from_cancel 傳送 ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

針對多對等 PostgreSQL 節點啟用高可用性路由與只讀重試：

```moonbit
// 支援以逗號分隔的多節點連接字串解析與對衝建連
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() 封裝了 Executor 介面，傳輸中斷時進行故障轉移並安全重試
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // 寫入查詢斷線後不會靜默重播
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## 效能優化設計

- 共享 [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` 全雙工微批次合併（`auto_pipeline` 預設開啟，支援透過 `auto_pipeline` 與 `auto_pipeline_limit` 調整或關閉）：同一連接上的並發請求經過調度片微批次寫入合併後發出，回應則在 Leader-Follower 讀取協程中按線序歸位
- 帶外查詢取消與可觀測性：`Client` 在握手階段記錄 `BackendKeyData`，可透過 `cancel_query()` 傳送 `CancelRequest` 終止伺服端的慢速查詢，支援 `cancel_on_timeout` 定時取消以及 `on_query` 鉤子記錄 SQL 耗時
- `COPY` 串流匯入匯出：透過獨佔通道同步支援 `copy_in` 批量寫入與 `copy_out` 逐幀回調輸出，搭配有界連接池 `Pool` 隔離並發事務
- `@lru.Lru` 預編譯語句快取、二進位結果欄位解碼與單趟去重：形狀相同的 SQL 按參數 OID 分片快取預編譯句柄；首次建表進入快取時，依據 `@pg_proto.supports_binary_result` 預先計算 `result_formats`，快取命中執行時，對具備原生二進位解碼能力的欄位請求二進位結果格式，而自訂 `type_map` 或日期時間欄位則保留文字格式；並發冷啟動相同 SQL 時，透過 `@rt.Waiter` 合併預編譯請求；快取淘汰時將 `Close(S)` 訊息合併至新語句的單次往返中
- 事務狀態保護：阻止在 `with_tx` 之外傳送裸 `BEGIN`、`COMMIT`、`ROLLBACK`；當 `with_tx` 內部發生異常或外部 `@rt.race` 取消時，於不可取消區回傳 `ROLLBACK`

## 介面說明

### 組態與單機客戶端

- `Config::from_url(url)`：解析 `postgres://` / `postgresql://` 連接字串，支援 `sslmode`（`prefer` / `allow` 設定 `tls_optional`，伺服端拒絕 TLS 時回退純文字；`require` / `verify-*` 要求 TLS）、`sslrootcert`、`sslnegotiation=direct`、`application_name`、`connect_timeout` 與 `auto_pipeline`；`Config` 另支援 `cancel_on_timeout`、`on_query`、`query_timeout_ms`、`stmt_cache_capacity` 與 `dialer` 組態
- `Client`：`connect(conf)`、`connect_with(tr, conf)`、`with_client(conf, f)`、`query`、`query_one`、`query_scalar`、`exec`、`simple_query`、`with_tx`、`ping()`、`copy_in`、`copy_out`、`backend_key`、`cancel_query`、`auto_pipeline_enabled`、`flush_count`、`is_idle()`、`is_closed()`、`in_transaction()`、`transaction_status()`、`server_parameter(name)`、`next_notification()`、`try_next_notification()`、`take_notices()`、`set_type_decoder`、`close()`、`close_graceful()`
- `Notification`：非同步通知結構體，包含 `pid`、`channel`、`payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：基於信號量的有界非同步連接池，支援 `with_conn`、`with_tx`、`idle_count()`、`total_count()`、`is_closed()`、`close()`，並實作 `Executor`
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor` 的實作方只需提供 `query` 與 `simple_query`，`query_one` 與 `exec` 則基於 `query` 提供預設實作

### 高可用性對等客戶端與錯誤類型

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：透過 `node : Config` 複用單節點配置範本，並結合對等節點集合與退避、對沖參數，由 [peer](https://github.com/anydb-run/api/tree/main/peer) 進行調度
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：為只讀路由實作 `Executor` 並提供 `query_scalar`，供倉儲邏輯切換對等從節點或同主實例
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`，並提供 `is_transport()` 與 `message()` 方法

底層協議編解碼請參閱 [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)。

## 本機容器測試

目錄內包含雙節點 PostgreSQL SCRAM-SHA-256 測試環境，請參閱 [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml)。設定 `ANYDB_LIVE_DOCKER=1` 並執行 `moon test --target native pg`，即可運行真實資料庫的端到端整合測試。
