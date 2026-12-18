# conn

跨 PostgreSQL 與 Valkey 共享的底層連接引擎，提供全雙工微批次合併 Leader-Follower 管線、按鍵單飛建立連接的快取池，以及有界信號量連接池。

將全雙工 socket 讀寫、非同步寫入合併、`@rt.pause()` 批次刷寫、Leader-Follower 回應解碼與分發、並行取消跳過，以及獨佔事務閘控集中於同一個套件內，使上層協議客戶端能專注於框架解析與語義層。底層滑動流式讀取緩衝區 `ReadBuf` 位於 [buf](https://github.com/anydb-run/api/tree/main/buf)。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/conn",
}
```

基於傳輸層與協議編解碼適配器建立通用全雙工管線，並在連接池中依節點位址複用連接：

```moonbit
// 透過 Codec 適配請求與回應的框架流協議
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// 全雙工並行執行，內部自動將相鄰請求微批次合併後寫入
let reply = pipe.execute(wire_bytes, req)

// 依位址快取連接，並行首次連接時自動單飛合併
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## 設計與效能

- 微批次寫入合併：進入寫入互斥閘後，先快取待發框架並使用 `@rt.pause()` 讓出目前微任務的調度時片，將同一回合並行協程提交的訊息合併為單次寫入；上限受 `WRITE_COALESCE_LIMIT` 約束，以減少系統呼叫與邊緣執行時期的往返互動
- Leader-Follower 讀取收斂：同一時刻僅由一名領航協程讀取傳輸流，並依次將資料遞送給隊首請求，或跳過已取消的請求；在完成或退出前喚醒下一位等待者，避免讀者並行爭搶與管線錯位
- 事務獨佔閘控：`with_exclusive` 會阻塞後續的一般並行請求，直到事務或批次操作收斂為止，防止其他協程的寫入混入事務流

## 介面說明

### 協議適配器與全雙工管線

- `Codec[Req, Resp]` 與 `StepResult[Resp]`：透過 `feed`、`step`、`on_fatal` 將分塊二進位輸入與請求完成判定解耦；`StepResult` 包含 `NeedMore`、`Done(Resp)`、`Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`：建立全雙工連接管線
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`：提交位元組切片或直接寫入共享 `@buf.ByteBuf`，並等待回應
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`：獨佔事務閘控、單步泵送並推送框架，以及等待寫入佇列空閒
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`：管線狀態查詢與故障收斂

### 連接池與錯誤分類

- `Pool(is_closed~, close_conn~, closed_error~)`：支援按鍵單飛複用的連接池，提供 `acquire(key, open)`、`get_if_live(key)`、`invalidate(key)`、`close_all()`、`is_closed()`、`length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`：基於信號量的有界借還連接池，支援歸還健康檢查與 `with_conn(f)`、`idle_count()`、`total_count()`、`is_closed()`、`close()`
- `classify_error(err)` 與 `ErrKind`（`Closed`、`Timeout`、`Transport(String)`、`Other`）：將底層錯誤歸類為統一錯誤類別

源碼與測試見 [conn](https://github.com/anydb-run/api/tree/main/conn)。
