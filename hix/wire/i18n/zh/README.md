# hix/wire

`hix` RPC 二进制线协议定义与零拷贝帧编解码库。

定义客户端批量请求 `CallLi`（`icode` 编码）与服务端流式响应帧 `Frame` 的线格式，内置无符号变长整数 LEB128 编解码、状态枚举映射以及批处理边界校验。

运行时调度实现见 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)。

## 使用示例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

构造批量请求校验并编解码响应帧：

```moonbit
// 构造包含扩展数据的批量调用并校验边界
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// 编码并流式遍历响应帧
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## 接口说明

### 批量请求与扩展

- `CallLi(id_li, func_li, arg_li, extra_li?)`：单次 HTTP 请求携带的批量调用描述，支持 `icode_encode()`、`icode_decode(bytes, limit?)` 与 `check(batch_limit?, max_arg_len?, max_body_len?)` 参数合法性校验
- `CallExtra(ExtraKind, Bytes)`：附加在整批请求上的扩展载荷，字段为 `kind` 与 `data`
- `ExtraKind`：扩展类型枚举，当前提供 `CaptchaAnswer` 及 `to_byte()` 转换方法
- `EXTRA_CAPTCHA_ANSWER`：验证码答案扩展类型字节常量
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`：默认单批调用上限、单参数长度上限与总请求体上限

### 响应帧与状态机

- `Frame(call_id, state, payload)`：单条 RPC 响应帧结构，格式为 `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`：编码为 `Bytes` 或直接追加写入 `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`：从指定偏移解码单帧或零拷贝载荷切片，返回下一帧偏移位置
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`：解码全部响应帧或按帧回调遍历（回调返回 `false` 时提前终止）
- `State`：帧状态枚举，含 `Ok`、`StreamItem`、`StreamEnd`、`Err`、`Captcha`、`NeedSignin`、`NoPermission`、`RateLimit`、`Timeout`、`MissFunc`、`ArgsInvalid`、`BatchLimit`、`Internal`、`MiddlewareErr`，提供 `to_byte()`、`from_byte(b)` 与 `is_terminal()`
- `FrameError`：帧解码错误类型，包含 `Truncated`、`Overflow`、`NonMinimalVarint`、`BadState(Byte)` 与 `message()`
