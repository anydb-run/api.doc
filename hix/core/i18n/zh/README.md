# hix/core

`hix` 服务端 RPC 核心运行时，负责解码批量请求、并发调度子调用并按完成顺序流式写回响应帧。

通过响应头写屏障协调 `Set-Cookie` 与响应头写入，通过批量上下文缓存复用同批次内的身份、验证码等异步提取结果，并在客户端断开或超时时自动取消未完成任务。

线上通信协议定义见 [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)，HTTP 服务底座见 [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

实现 `RpcHandler` 并挂载为 HTTP 服务：

```moonbit
priv struct MyApi {
  ext_user : @core.ExtKey[String]
}

impl @core.RpcHandler for MyApi with fn func_meta(_self, func_id) {
  match func_id {
    1U => { is_stream: false, writes_head: false, name: "echo", }
    2U => { is_stream: false, writes_head: true, name: "signin", }
    3U => { is_stream: true, writes_head: false, name: "ticks", }
    _ => @core.FuncMeta::default()
  }
}

impl @core.RpcHandler for MyApi with fn call(self, ctx, func_id, _call_id, arg, tx) {
  match func_id {
    1U => {
      // 同批次内多次调用共享同一提取器结果
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // 声明 writes_head 后可安全写入响应头与 Cookie
      @core.SetCookie(ctx).set_max("sid", "tok")
      @core.SetHeader(ctx).set("X-Role", "member")
      tx.send_ok("ok")
    }
    3U => {
      let stx : @core.StreamTx[UInt32] = @core.StreamTx(tx)
      for i in 0U..<5U {
        if !stx.send(i) {
          break
        }
      }
      tx.send_status(StreamEnd)
    }
    _ => tx.send_status(MissFunc)
  }
}

// 挂载到路由器并配置批处理参数
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## 接口说明

### 服务调度与配置

- `RpcHandler`：服务端点分发特征，包含 `func_meta(func_id)` 与异步 `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`：函数静态调度元数据，含 `is_stream`、`writes_head` 与 `name` 字段，可用 `FuncMeta::default()` 构建默认值
- `RpcConfig`：批量限制与超时配置，包含 `batch_limit`、`max_arg_len`、`max_body_len`、`call_timeout_ms`、`stream_timeout_ms` 与 `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`：计算包含元数据开销在内的请求体字节上限
- `RpcService(handler, cfg?)`：将 `RpcHandler` 包装为 `@srv.Service`，接收 `PUT` 批量请求并流式返回帧
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`：写响应头屏障的默认等待超时毫秒数

### 批量上下文与提取器

- `Ctx(req, extra_li?, resp_headers?)`：单次 HTTP 批量请求共享的执行上下文
- `Ctx::extract(key, loader)`：按类型化键 `ExtKey[T]` 在同一批次内仅执行一次 `loader` 并缓存结果或错误
- `ExtKey()`：分配全局唯一的批量提取器类型键
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`：读取底层请求头、域名、解析后的客户端 IP、请求属性与环境变量
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`：按类型字节读取批量扩展载荷或验证码答案
- `Ctx::resp_headers()`：获取将在写屏障释放后发出的响应头集合
- `ClientIp` / `extract_client_ip(ctx)`：提取经 `@mw.RealIp` 或对端地址解析的客户端 IP，`to_string()` 转为字符串
- `SetHeader(ctx)`：提供 `set(name, value)` 与 `append(name, value)` 写入响应头
- `SetCookie(ctx)`：提供 `set(attr)`、`set_max(name, value, domain?)` 与 `del(name, domain?)` 写入 `Set-Cookie`

### 响应帧与流式发送

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`：发送成功状态帧与 `icode` 编码返回值
- `FrameTx::send_err(err)`：发送业务错误帧与 `icode` 编码错误值
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`：发送指定协议状态帧并自动释放写屏障
- `FrameTx::release_head()` / `FrameTx::is_closed()`：手动释放写屏障或检测客户端是否已断开
- `StreamTx(tx)`：包装 `FrameTx` 的服务端流式发送器，提供 `send(item)`、`send_raw(payload)` 与 `is_closed()`
- `StatusError`：提取器或辅助逻辑抛出的状态异常，包含 `Status(@wire.State, Bytes)`、`from_state(state)`、`with_payload(state, val)` 与 `message()`
