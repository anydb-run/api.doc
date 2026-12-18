# vk

纯 MoonBit 实现的异步 Valkey / Redis 客户端，同时支持 Native 与 Cloudflare Workers `cloudflare:sockets` Wasm-GC 目标。

覆盖单机直连（`Client`）、对称多对等端高可用（`PeerClient`）、Valkey Cluster 分片集群（`Cluster`）以及 Valkey Sentinel 主从哨兵发现（`Sentinel`），统一抽象在 `Executor` 接口之上，并提供类型化命令函数库、`Script` 缓存以及全游标扫描辅助。

## 使用示例

将连接串交给 `with_url`，回调结束时自动关闭连接。`server_version` 从 `INFO server` 中读取 Valkey 版本，缺少该字段时读取 Redis 版本。

```moonbit
let version = @vk.with_url("valkey://cache1,cache2/0", db => {
  @vk.server_version(db)
})
```

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/vk",
  "anydb/api/hio/exec",
}
```

单机连接与并发管道、单往返原子事务批处理以及哈希全表扫描：

```moonbit
let conf = @vk.Config::from_url("valkey://:vkpass@127.0.0.1:6379/0")
@vk.with_client(conf, client => {
  // 同一条链路并发发出请求并微批刷写
  let _ = @exec.all([
    () => @vk.set_ok(client, "k1", "v1"),
    () => @vk.set_ok(client, "k2", "v2"),
  ])

  // 单往返完成 MULTI ... EXEC 批处理
  let tx_replies = client.tx_batch([
    ["SET", "order:1", "paid"],
    ["INCR", "orders:total"],
  ])

  // 遍历 HSCAN 游标批次合并完整映射
  let fields = @vk.hscan_all(client, "profile:1")
  let _ = (tx_replies, fields)
})
```

连接分片集群并跨槽并行汇聚读取：

```moonbit
let cconf = @vk.ClusterConfig::from_seeds(["127.0.0.1:17001"])
@vk.with_cluster(cconf, cluster => {
  // 计算哈希槽位直达目标分片节点并处理 MOVED / 单往返 ASKING 重定向
  let _ = @vk.set_ok(cluster, "session:abc", "active")

  // 按目标分片节点并行散列执行后还原调用者键顺序
  let values = cluster.mget(["key_a", "key_b", "key_c"])
  let _ = values
})
```

接入 Sentinel 哨兵实现主从发现、角色校验与读写分离：

```moonbit
let rw_conf = @vk.SentinelConfig::from_sentinels(
  ["127.0.0.1:26379"],
  master_name="mymaster",
  role=@vk.SentinelRole::Primary,
  node=@vk.Config("", password=Some("vkpass")),
)
@vk.with_sentinel(rw_conf, primary => {
  // 连接时校验 ROLE 角色；遭遇主库降级 READONLY 时驱逐缓存连接且不重放写命令
  let _ = @vk.set_ok(primary, "cfg:ver", "2")
})
```

## 算法与性能优化

- 自动管道默认开启：`auto_pipeline` 默认为 `true`，并发协程请求通过 [conn](https://github.com/anydb-run/api/tree/main/conn) 微批合并写入（可通过配置或 URL `?auto_pipeline=false` 关闭），并暴露 `auto_pipeline_enabled` 与 `flush_count`
- 统一二进制安全泛型接口：命令函数直接接收 `&@vk_proto.ToArg` 参数与 `ArrayView[K]` 切片并用 `T : @vk_proto.FromResp` 解码返回（支持 `String`、`Bytes`、`BytesView` 与整型等直接混用，无需独立冗余的 `*_bytes` 命令族），同时支持 Cluster 二进制键哈希计算、跨节点并行批量读取以及 `PubSub` 二进制订阅载荷
- 单往返握手：`Client::connect_with` 在单次往返中合并发送 `HELLO 3` 与 `SELECT`，对老旧服务器降级到 `AUTH` + `CLIENT SETNAME` + `SELECT`
- 常数时间分片表与过期节点清理：`Cluster` 维护定长整型槽位映射表 `FixedArray[Int32]` 与 `@conn.Pool`；解析 `CLUSTER SLOTS` 时支持空 IP 回退到 Seed 主机地址并在拓扑刷新时按活跃槽位重建节点索引、清理下线节点连接；结合 `ClusterReadMode`（`PrimaryOnly` / `PreferReplica` / `ReplicaOnly`）对只读命令发送 `READONLY` 路由至从节点，同时支持同槽原子事务 `tx_batch_for_key`
- 单往返 `ASK` 迁移重定向与散列汇聚：遇到临时迁移槽返回 `ASK` 时在单次往返内合并发出 `[ASKING, cmd]`；`mget`、`mget_bytes`、`pipeline_by_key` 与 `pipeline_by_key_bytes` 按物理分片分桶并用 `@rt.map_concurrent` 并行执行，遇到迁移拆分时逐键兜底并恢复原键序
- 防脑裂哨兵切换与推送感知：通过 `SENTINEL GET-MASTER-ADDR-BY-NAME` 与 `SENTINEL REPLICAS` 定位节点并执行 `ROLE` 校验；配合 `watch_failover` 监听哨兵 `+switch-master` 事件失效旧主缓存连接，只读安全指令与全只读管道按退避重试

## 接口说明

### 客户端模式与统一执行器

- `Executor`：`cmd`、`pipeline` 通用执行接口，配合辅助函数 `cmd_as`、`with_client`、`with_peer`、`with_cluster`、`with_sentinel`
- `Client` / `Config` / `Tx`：单连接客户端、`Config::default()` 默认节点模板、`with_tx`（错误时发送 `DISCARD`）与单往返 `tx_batch`、`auto_pipeline_enabled`、`flush_count`、`is_closed()`、异步推送队列 `next_push` / `try_next_push`；`cmd` / `pipeline` 拒绝 `(P|S)SUBSCRIBE` / `(P|S)UNSUBSCRIBE`（使用 `PubSub`）与裸 `MULTI` / `EXEC` / `DISCARD`（使用 `with_tx` / `tx_batch`），`AUTH` / `SELECT` / `WATCH` 等会话命令可在独占 `Client` 上使用
- `PeerClient` / `PeerConfig`：基于 [peer](https://github.com/anydb-run/api/tree/main/peer) 的对等节点故障转移与平滑权重负载均衡，通过 `node : Config` 复用单节点连接模板，内置协议控制命令守卫防止污染连接状态
- `Cluster` / `ClusterConfig` / `ClusterReadMode`：通过 `node : Config` 配置节点参数，提供 `cmd_for_key`、`cmd_for_key_bytes`、`tx_batch_for_key`、`mget`、`mget_bytes`、`pipeline_by_key`、`pipeline_by_key_bytes`、`refresh_slots`、`slot_node`、`node_count`、`is_closed`
- `Sentinel` / `SentinelConfig` / `SentinelRole`：通过 `node : Config` 配置数据节点模板，提供 `active_addr`、`refresh`、`watch_failover`、`with_tx`、`tx_batch`、`is_closed`
- `PubSub` / `PubSubMessage`：专用订阅客户端，提供文本默认 `subscribe` / `psubscribe` / `ssubscribe` / `unsubscribe` / `punsubscribe` / `sunsubscribe` 与二进制安全 `*_bytes` 变体，支持断线重连重订阅
- `VkError`：`Transport(String)`、`Protocol(String)`、`Server(String)`、`Decode(String)`、`Timeout`、`Closed`，提供 `is_transport()` 与 `message()` 方法

### 强类型命令与扩展工具

- 通用命令执行与类型转换：`cmd_as(exec, args)` 直接执行原始命令并将响应解码为目标 `FromResp` 类型
- 统一泛型命令库：String（含 `set_ok` 返回布尔写入确认、`set` 支持 `GET` 泛型解码、`get` / `getdel` / `mget` / `mset` / `incrby` / `decrby`）、Hash、List、Set、Sorted Set、过期与通用键空间命令全部支持 `&@vk_proto.ToArg` 输入与 `FromResp` 按调用方类型解码（文本与二进制共用同一套函数）
- 流与地理空间：`StreamEntry`、`xadd`、`xlen`、`xdel`、`xrange`、`xread`、`xgroup_create`、`xreadgroup`、`xack`、`geoadd`、`geodist`、`geopos`、`geosearch`
- `scan`、`hscan`、`sscan`、`zscan` 及 `*_all`：自动推进泛型游标直至完整遍历结束
- `Script`（`Script(code)` / `invoke(exec, keys?, args?, read_only?)`）、`eval_script`、`evalsha`、`eval_ro`、`evalsha_ro`、`script_load`：缓存 `SHA-1` 并在 `NOSCRIPT` 时重加载回退

底层 RESP3 / RESP2 编解码见 [vk_proto](https://github.com/anydb-run/api/tree/main/vk_proto)。

## 本地容器测试

目录下配置了多服务测试拓扑，见 [vk/docker/docker-compose.yml](https://github.com/anydb-run/api/tree/main/vk/docker/docker-compose.yml)：

- 默认配置启动对称高可用 Valkey 实例
- 启用 `sentinel` profile 启动主从复制加哨兵拓扑
- 启用 `cluster` profile 启动分片集群并完成槽位分配

设置 `ANYDB_LIVE_DOCKER=1` 并运行 `moon test --target native vk` 即可验证实时容器场景。
