# hix/bench

`hix` RPC 框架微基准与端到端调度性能测试套件，涵盖线协议编解码、Cookie 编码与服务端并发请求分发，并与 Rust 原生 `hix` 参考实现对比。

核心组件见 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)、[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) 与 [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)。

## 运行方式

在 Native 或 Wasm-GC 下运行 release 基准：

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

运行 Native、Wasm-GC 与 Rust 对照组全套基准并输出汇总：

```bash
bun ./hix/bench/script/run.js
```

## 评测项目

- `frame_encode_16` / `frame_encode_into_16`：批量响应帧独立编码与缓冲区复用编码
- `frame_decode_16` / `frame_decode_view_16`：批量响应帧全量解码与零拷贝视图遍历
- `call_li_roundtrip_8`：`CallLi` 批量请求 `icode` 编解码与参数校验往返
- `b64url_roundtrip_64`：设备 Cookie 的 base64url 编解码吞吐
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：单次一元调用、并发批量调用与服务端流式推送端到端调度
- `cookie_i_existing`：挂载 `CookieI` 中间件并携带合法设备 Cookie 的完整 RPC 链路耗时
