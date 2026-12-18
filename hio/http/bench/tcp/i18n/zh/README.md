# http/bench/tcp

HTTP/1.1 环回 TCP 服务器吞吐对比基准，在同一本机环回并发压测下对比自研 [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) 与官方 `moonbitlang/core/async/http` 服务端性能。

内存级微基准见 [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)。

## 运行方式

本基准仅支持 Native 目标，可直接运行或通过汇总脚本输出吞吐对比：

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## 评测项目

- `tcp_get_c1_300`：单条持久连接连续请求 `GET /health`
- `tcp_get_c16_1600`：多路并发持久连接请求 `GET /health`
- `tcp_put128_c16_1600`：多路并发持久连接发送 128 字节载荷的 `PUT /echo` 回显请求
