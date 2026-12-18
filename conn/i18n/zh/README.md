# conn

跨 PostgreSQL 与 Valkey 共享的底层连接引擎，提供全双工微批合并 Leader-Follower 管道、按键单飞建连缓存池以及有界信号量连接池。

将全双工套接字读写、异步写合并、`@rt.pause()` 批量刷写、Leader-Follower 响应解码分发、并发取消跳过以及独占事务门控集中在同一包内，使上层协议客户端专注在帧解析与语义层。底层滑动流式读缓冲 `ReadBuf` 位于 [buf](https://github.com/anydb-run/api/tree/main/buf)。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/conn",
}
```

基于传输层与协议编解码适配器构建通用全双工管道，并在连接池中按节点地址复用连接：

```moonbit
// 通过 Codec 适配请求与响应帧流协议
let pipe = @conn.Pipeline(
  transport,
  codec,
  closed_error=() => ClosedErr,
  map_net_error=err => TransportErr(err.message()),
)

// 全双工并发执行，内部自动微批合并相邻请求写入
let reply = pipe.execute(wire_bytes, req)

// 按地址缓存连接，并发首连自动单飞合并
let pool = @conn.Pool(
  is_closed=c => c.is_closed(),
  close_conn=c => c.close(),
  closed_error=() => ClosedErr,
)
let client = pool.acquire("127.0.0.1:6379", () => connect_node())
```

## 设计与性能

- 微批写合并：写入互斥门下先缓存待发帧并用 `@rt.pause()` 让出当前微任务调度片，将同轮并发协程提交的报文拼合为单次写入，上限受 `WRITE_COALESCE_LIMIT` 约束，减少系统调用与边缘运行时交互往返
- Leader-Follower 读取收敛：同一时刻仅由一名领航协程读取传输流，依次投递给队首请求或跳过已取消请求，完成或退出前唤醒下一名等待者，避免读者并发争抢与管道错位
- 事务独占门控：`with_exclusive` 阻塞后续普通并发请求直至事务或批量操作收敛，防止其他协程写入混入事务流

## 接口说明

### 协议适配器与全双工管道

- `Codec[Req, Resp]` 与 `StepResult[Resp]`：通过 `feed`、`step`、`on_fatal` 将分块二进制输入与请求完成判定解耦；`StepResult` 包含 `NeedMore`、`Done(Resp)`、`Failed(Error)`
- `Pipeline(transport, codec, closed_error~, map_net_error~, coalesce_limit?)`：创建全双工连接管道
- `execute(wire, req, timeout_ms?, bypass_tx_gate?)` / `execute_with(encode_into, req, timeout_ms?, bypass_tx_gate?, on_flushed?)`：提交字节切片或直接写入共享 `@buf.ByteBuf` 并等待响应
- `with_exclusive(f)` / `pump_once()` / `wait_tx_idle(timeout_ms?)`：独占事务门控、单步泵取推送帧以及等待写队列空闲
- `auto_pipeline_enabled()` / `flush_count()` / `inflight_length()` / `is_idle()` / `is_closed()` / `fail_all(err)` / `transport()`：管道状态查询与故障收敛

### 连接池与错误分类

- `Pool(is_closed~, close_conn~, closed_error~)`：按键单飞复用的连接池，提供 `acquire(key, open)`、`get_if_live(key)`、`invalidate(key)`、`close_all()`、`is_closed()`、`length()`
- `BoundedPool(max_size?, acquire_timeout_ms?, open~, is_healthy~, close_conn~, closed_error~, timeout_error?)`：基于信号量的有界借还连接池，支持归还健康检查与 `with_conn(f)`、`idle_count()`、`total_count()`、`is_closed()`、`close()`
- `classify_error(err)` 与 `ErrKind`（`Closed`、`Timeout`、`Transport(String)`、`Other`）：将底层错误归类为统一错误类别

源码与测试见 [conn](https://github.com/anydb-run/api/tree/main/conn)。
