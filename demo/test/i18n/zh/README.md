# 验证首页

在 `demo/` 下运行 `bun run test`，自动生成客户端并测试原生服务和 workerd。

- MoonBit 测试检查页面路由、无效请求和参数解码错误。
- Bun 测试通过生成的客户端查询模拟数据库。两个服务收到查询后才一起回复，以此验证并发。测试还覆盖缺少配置、节点切换和单端故障。

运行 `bun run docker test` 额外连接本地 PostgreSQL 和 Valkey 容器，验证两种运行环境都能读到版本。测试后用 `bun run docker down` 停止容器。
