# http/bench

HTTP 协议基础组件、中间件管线与 HTTP/1.1 管线化服务微基准套件，测量请求头解析、路由分发与内存管道连接处理耗时。

涵盖 [http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) 与 [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)，真实环回 TCP 对比见 [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)。

## 运行方式

在 Native 或 Wasm-GC 下运行内存级 HTTP 微基准：

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

一键运行 Native、Wasm-GC 微基准与环回 TCP 对照测试：

```bash
bun ./http/bench/script/run.js
```

## 评测项目

- `headers_get_set_64`：`Headers` 大小写不敏感查询、设置与删除操作
- `cookie_get_multi_64`：`@base.cookie_get` 从多键值对 `Cookie` 请求头提取指定字段
- `router_mw_put_16`：`Router` 经过 `Cors`、`RealIp` 与 `TraceLog` 中间件栈的 `PUT` 路由分发
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` 在内存管道上的 HTTP/1.1 管线化 `GET` 与 `PUT` 请求处理
