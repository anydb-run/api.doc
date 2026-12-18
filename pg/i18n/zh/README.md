# pg

纯 MoonBit 实现的异步 PostgreSQL 客户端，基于共享管道与传输层支持 Native 与 Cloudflare Workers `cloudflare:sockets` Wasm-GC 目标。

支持 SCRAM-SHA-256 / MD5 / 明文认证、Direct TLS 与 StartTLS 升级、并发管道请求、`with_tx` 独占自动回滚事务、基于 `@lru.Lru` 的定容预编译语句缓存、单往返缓存未命中预编译合并、`LISTEN` / `NOTIFY` 异步通知通道、有界连接池（`Pool`）以及多对等端故障转移与对冲建连（`PeerClient` 与 `ReadOnly`）。

## 使用示例

将连接串交给 `with_url`，回调结束时自动关闭连接。只读查询用 `read_only()`，连接中断时可切换节点重试。

```moonbit
let version : String? = @pg.with_url("postgres://demo@db1,db2/demo", db => {
  db.read_only().query_scalar("SELECT version()")
})
```

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/pg",
  "anydb/api/hio/exec",
}
```

通过连接字符串连接单机 PostgreSQL 并执行并发查询与事务：

```moonbit
// 通过 URI 构建配置并利用 with_client 自动托管关闭
let conf = @pg.Config::from_url("postgres://alice:secret@127.0.0.1:5432/demo")
@pg.with_client(conf, client => {
  // 同一连接内并发管道复用与预编译缓存命中
  let (u1, u2) = @exec.join2(
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[1L]),
    () => client.query_scalar("SELECT name FROM users WHERE id = $1", params=[2L]),
  )
  let _ = (u1, u2)

  // 独占事务：函数抛错或遭遇异步取消时通过 protect_from_cancel 发送 ROLLBACK
  let _ : Unit = client.with_tx(tx => {
    let _ = tx.exec("UPDATE accounts SET bal = bal - $1 WHERE id = $2", params=[10L, 1L])
    let _ = tx.exec("UPDATE accounts SET bal = bal + $1 WHERE id = $2", params=[10L, 2L])
  })
})
```

面向多对等 PostgreSQL 节点启用高可用路由与只读重试：

```moonbit
// 支持逗号分隔多节点连接串解析与对冲建连
let peer_conf = @pg.PeerConfig::from_url(
  "postgres://alice:secret@10.0.0.1:5432/demo,postgres://alice:secret@10.0.0.2:5432/demo",
  hedge_ms=40,
)
@pg.with_peer(peer_conf, peer => {
  // read_only() 封装了 Executor 接口，传输断开时故障切换并安全重试
  let ro = peer.read_only()
  let row = ro.query_one("SELECT version()")
  // 写查询断线后不会静默重放
  let affected = peer.exec("DELETE FROM sessions WHERE expired < now()")
  let _ = (row, affected)
})
```

## 性能优化设计

- 共享 [conn](https://github.com/anydb-run/api/tree/main/conn) `Pipeline` 全双工微批合并（`auto_pipeline` 默认开启，支持通过 `auto_pipeline` 与 `auto_pipeline_limit` 调节或关闭）：同一连接上的并发请求经过调度片微批写合并发出，响应在 Leader-Follower 读取协程中按线序归位
- 带外查询取消与可观测性：`Client` 在握手阶段记录 `BackendKeyData`，可通过 `cancel_query()` 发送 `CancelRequest` 中止服务端慢查询，支持 `cancel_on_timeout` 定时取消及 `on_query` 钩子记录 SQL 耗时
- `COPY` 流式导入导出：通过独占通道同步支持 `copy_in` 批量写入与 `copy_out` 逐帧回调输出，配合有界连接池 `Pool` 隔离并发事务
- `@lru.Lru` 预编译语句缓存、二进制结果列解码与单飞去重：同形状 SQL 按参数 OID 分片缓存预编译句柄；首次建表入缓存时依据 `@pg_proto.supports_binary_result` 预计算 `result_formats`，缓存命中执行时对具备原生二进制解码能力的列请求二进制结果格式而对自定义 `type_map` 或日期时间列保留文本格式；并发冷启动相同 SQL 时通过 `@rt.Waiter` 归并预编译请求；缓存淘汰时将 `Close(S)` 报文合并入新语句的单次往返
- 事务状态保护：阻止在 `with_tx` 之外发送裸 `BEGIN`、`COMMIT`、`ROLLBACK`；在 `with_tx` 内部发生异常或外部 `@rt.race` 取消时，于不可取消区发回 `ROLLBACK`

## 接口说明

### 配置与单机客户端

- `Config::from_url(url)`：`postgres://` / `postgresql://` 连接串解析，支持 `sslmode`（`prefer` / `allow` 设置 `tls_optional`，服务端拒绝 TLS 时回退明文；`require` / `verify-*` 要求 TLS）、`sslrootcert`、`sslnegotiation=direct`、`application_name`、`connect_timeout` 与 `auto_pipeline`；`Config` 额外支持 `cancel_on_timeout`、`on_query`、`query_timeout_ms`、`stmt_cache_capacity` 与 `dialer` 配置
- `Client`：`connect(conf)`、`connect_with(tr, conf)`、`with_client(conf, f)`、`query`、`query_one`、`query_scalar`、`exec`、`simple_query`、`with_tx`、`ping()`、`copy_in`、`copy_out`、`backend_key`、`cancel_query`、`auto_pipeline_enabled`、`flush_count`、`is_idle()`、`is_closed()`、`in_transaction()`、`transaction_status()`、`server_parameter(name)`、`next_notification()`、`try_next_notification()`、`take_notices()`、`set_type_decoder`、`close()`、`close_graceful()`
- `Notification`：异步通知结构体，包含 `pid`、`channel`、`payload`
- `Pool` / `PoolConfig` / `with_pool(conf, f)`：基于信号量的有界异步连接池，支持 `with_conn`、`with_tx`、`idle_count()`、`total_count()`、`is_closed()`、`close()` 并实现 `Executor`
- `Executor`、`Tx`、`QueryResult`、`Row`：`Executor` 实现方只需提供 `query` 与 `simple_query`，`query_one` 与 `exec` 基于 `query` 提供默认实现

### 高可用对等客户端与错误类型

- `PeerConfig` / `PeerConfig::from_hosts(hosts, node~, ...)` / `PeerConfig::from_url(url, ...)`：通过 `node : Config` 复用单节点配置模板，并结合对等节点集合与退避、对冲参数由 [peer](https://github.com/anydb-run/api/tree/main/peer) 调度
- `PeerClient`：`connect(conf)`、`with_peer(conf, f)`、`read_only()`、`exec`、`query`、`query_one`、`query_scalar`、`simple_query`、`with_tx`、`ping()`、`active_peer()`、`is_closed()`、`reconnect()`、`close()`
- `ReadOnly`：为只读路由实现 `Executor` 并提供 `query_scalar`，供仓储逻辑切换对等从节点或同主实例
- `PgError`：`Transport(String)`、`Protocol(String)`、`Auth(String)`、`Server(@pg_proto.ServerError)`、`Decode(String)`、`Timeout`、`Closed`，提供 `is_transport()` 与 `message()` 方法

底层协议编解码见 [pg_proto](https://github.com/anydb-run/api/tree/main/pg_proto)。

## 本地容器测试

目录内包含双节点 PostgreSQL SCRAM-SHA-256 测试环境，见 [pg/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/pg/docker/docker-compose.yml)。设置 `ANYDB_LIVE_DOCKER=1` 运行 `moon test --target native pg` 即可执行真实数据库端到端集成测试。
