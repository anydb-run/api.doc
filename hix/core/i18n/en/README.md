# hix/core

The `hix` server-side RPC core runtime, responsible for decoding batch requests, concurrently scheduling sub-calls, and streaming response frames back in completion order.

Coordinates `Set-Cookie` and response header writes via a response head write barrier. Reuses asynchronous extraction results—such as identity and verification codes—within the same batch through a batch context cache, and automatically cancels unfinished tasks when the client disconnects or times out.

See [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) for the online communication protocol definition, and [http/srv](https://github.com/anydb-run/api/tree/main/http/srv) for the HTTP service foundation.

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

Implement `RpcHandler` and mount it as an HTTP service:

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
      // Multiple calls within the same batch share the same extractor result
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // After declaring writes_head, response headers and Cookies can be written safely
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

// Mount to the router and configure batch processing parameters
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## Interface Documentation

### Service Scheduling and Configuration

- `RpcHandler`: A server-side endpoint dispatch signature, containing `func_meta(func_id)` and asynchronous `call(ctx, func_id, call_id, arg, tx)`.
- `FuncMeta`: Static scheduling metadata for a function, with `is_stream`, `writes_head`, and `name` fields. Use `FuncMeta::default()` to construct default values.
- `RpcConfig`: Configuration for batch limits and timeouts, including `batch_limit`, `max_arg_len`, `max_body_len`, `call_timeout_ms`, `stream_timeout_ms`, and `head_barrier_timeout_ms`.
- `RpcConfig::max_raw_len()`: Calculates the maximum request body size in bytes, including metadata overhead.
- `RpcService(handler, cfg?)`: Wraps an `RpcHandler` into an `@srv.Service`, accepting `PUT` batch requests and streaming response frames back.
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`: The default timeout in milliseconds for waiting on the response head write barrier.

### Batch Context and Extractors

- `Ctx(req, extra_li?, resp_headers?)`: The execution context shared by a single HTTP batch request.
- `Ctx::extract(key, loader)`: Executes `loader` only once per batch for a typed key `ExtKey[T]`, caching either the result or the error.
- `ExtKey()`: Allocates a globally unique type key for batch extractors.
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`: Read the underlying request headers, domain name, resolved client IP, request attributes, and environment variables.
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`: Read batch extension payloads or CAPTCHA answers by type byte.
- `Ctx::resp_headers()`: Get the set of response headers to be sent after the write barrier is released.
- `ClientIp` / `extract_client_ip(ctx)`: Extracts the client IP resolved by `@mw.RealIp` or from the peer address. Use `to_string()` to convert to a string.
- `SetHeader(ctx)`: Provides `set(name, value)` and `append(name, value)` to write response headers.
- `SetCookie(ctx)`: Provides `set(attr)`, `set_max(name, value, domain?)`, and `del(name, domain?)` to write `Set-Cookie` headers.

### Response Frames and Streaming Sends

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`: Sends a success status frame and a return value encoded with `icode`.
- `FrameTx::send_err(err)`: Sends a business error frame and an error value encoded with `icode`.
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`: Sends a protocol status frame of the specified type and automatically releases the write barrier.
- `FrameTx::release_head()` / `FrameTx::is_closed()`: Manually releases the write barrier or checks whether the client has disconnected.
- `StreamTx(tx)`: A server-side streaming sender that wraps `FrameTx`, providing `send(item)`, `send_raw(payload)`, and `is_closed()`.
- `StatusError`: A status exception thrown by extractors or auxiliary logic, containing `Status(@wire.State, Bytes)`, `from_state(state)`, `with_payload(state, val)`, and `message()`.
