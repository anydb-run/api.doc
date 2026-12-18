# hix/wire

`hix` RPC 二進位線路協定定義與零拷貝框架編解碼庫。

定義客戶端批次請求 `CallLi`（`icode` 編碼）與伺服器端串流回應框架 `Frame` 的線路格式，內建無符號變長整數 LEB128 編解碼、狀態枚舉映射以及批次處理邊界驗證。

執行時調度實作請見 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

建立批次請求驗證並編解碼回應框架：

```moonbit
// 建立包含擴充資料的批次呼叫並驗證邊界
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

// 編碼並串流遍歷回應框架
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## 介面說明

### 批次請求與擴充

- `CallLi(id_li, func_li, arg_li, extra_li?)`：單次 HTTP 請求所攜帶的批次呼叫描述，支援 `icode_encode()`、`icode_decode(bytes, limit?)` 與 `check(batch_limit?, max_arg_len?, max_body_len?)` 等參數合法性驗證
- `CallExtra(ExtraKind, Bytes)`：附加至整個批次請求的擴充有效負載，欄位為 `kind` 與 `data`
- `ExtraKind`：擴充類型枚舉，目前提供 `CaptchaAnswer` 與 `to_byte()` 轉換方法
- `EXTRA_CAPTCHA_ANSWER`：驗證碼答案擴充類型的位元組常數
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`：預設單批次呼叫上限、單參數長度上限與總請求體上限

### 回應框架與狀態機

- `Frame(call_id, state, payload)`：單個 RPC 回應框架結構，格式為 `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`：編碼為 `Bytes`，或直接追加寫入 `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`：從指定偏移量解碼單個框架或零拷貝有效負載切片，並回傳下一個框架的偏移量位置
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`：解碼所有回應框架，或逐框架回調遍歷（回調回傳 `false` 時提前終止）
- `State`：框架狀態枚舉，包含 `Ok`、`StreamItem`、`StreamEnd`、`Err`、`Captcha`、`NeedSignin`、`NoPermission`、`RateLimit`、`Timeout`、`MissFunc`、`ArgsInvalid`、`BatchLimit`、`Internal`、`MiddlewareErr`，提供 `to_byte()`、`from_byte(b)` 與 `is_terminal()`
- `FrameError`：框架解碼錯誤類型，包含 `Truncated`、`Overflow`、`NonMinimalVarint`、`BadState(Byte)` 與 `message()`
