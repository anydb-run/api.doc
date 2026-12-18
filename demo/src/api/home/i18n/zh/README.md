# 查询数据库版本

`versions(ctx, timeout_ms)` 从请求上下文读取 `PG_URL` 和 `VK_URL`。客户端只传超时毫秒数，服务端限制在 1 到 5000 毫秒之间。

`@exec.join2` 同时启动查询。[PostgreSQL 客户端](https://github.com/anydb-run/api/tree/main/pg)执行只读查询，[Valkey 客户端](https://github.com/anydb-run/api/tree/main/vk)优先读取 `valkey_version`，兼容只返回 `redis_version` 的服务。

`Versions` 的 `pg` 和 `vk` 字段各自返回 `Found(版本)`、`NotConfigured` 或 `Unavailable`。错误详情不会发给浏览器。
