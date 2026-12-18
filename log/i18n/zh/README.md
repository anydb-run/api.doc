# log

跨平台结构化日志库（支持 `native`、`wasm`、`wasm-gc`、`js`），零内部包依赖，耗时统一以毫秒为单位并保留一位小数（如 `ms=0.3`），支持按模块作用域过滤、慢请求/慢查询自动升级告警，并与 HTTP、`hix` RPC、PostgreSQL 和 Valkey 无缝整合。

## 核心特性

- **跨平台安全输出**：`native`/`js` 默认输出到标准输出，`wasm`/`wasm-gc` 默认空实现（避免引入 `spectest` 导入）；在 Cloudflare Workers 下由 [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) 自动挂载宿主 `console.debug`/`log`/`warn`/`error`。
- **统一耗时格式（ms，保留一位小数）**：借助 `@exec.now_us()` 与 `@log.us_to_ms(...)` 采集微秒级单调耗时，由 `@log.ms` 与 `format_ms` 统一渲染为保留一位小数的毫秒值（如 `ms=0.3`、`ms=12.0`）。
- **双格式支持**：支持人类可读的 `Text`（`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`）与单行 `Json`（`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`）。
- **作用域级别与慢阈值**：支持全局 `Level`（`Debug` / `Info` / `Warn` / `Error` / `Off`）、`set_scope_level` 分域控制，以及 `set_slow_ms` 或环境变量配置（`LOG_LEVEL`、`LOG_FORMAT`、`LOG_MAX_LEN`、`LOG_SLOW_MS`、`LOG_HTTP_SLOW_MS`、`LOG_RPC_SLOW_MS`、`LOG_PG_SLOW_MS`、`LOG_VK_SLOW_MS`）。
- **全链路自动打点**：
  - **HTTP**：`@mw.TraceLog::with_log()` 自动记录 `[http]` 请求方法（`GET`/`PUT`/`POST` 等）、路径、查询串、状态码、`ok`、客户端 IP 与耗时 `ms`。
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()` 配合 `hix/gen` 自动记录 `[rpc]` 函数名、调用 ID、解码后的请求参数（`#derive(Debug)`）、响应状态与状态码、业务错误、`ok` 与耗时 `ms`。
  - **PostgreSQL**：`@pg` 自动记录 `[pg]` 节点、库名、SQL、参数列表、`ok`、错误与耗时 `ms`。
  - **Valkey**：`@vk` 自动记录 `[vk]` 节点、命令或流水线摘要、参数（自动对 `AUTH` 与 `HELLO ... AUTH` 密码脱敏为 `"***"`）、`ok`、错误与耗时 `ms`。

## 快速上手

```moonbit
// 代码初始化（默认级别为 Off，避免影响测试和基准）
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// 或从环境变量初始化（例如 LOG_LEVEL=info LOG_FORMAT=json）
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
