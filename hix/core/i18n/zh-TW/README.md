# hix/core

`hix` 伺服器端的 RPC 核心執行階段，負責解碼批次請求、並行調度子呼叫，並依完成順序以串流方式寫回回應幀。

透過回應標頭的寫屏障協調 `Set-Cookie` 與回應標頭的寫入，透過批次情境快取複用同一批次中的身分、驗證碼等異步擷取結果，並在客戶端中斷或逾時時自動取消未完成的任務。

線上通訊協定的定義請參閱 [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)，HTTP 服務底層架構請參閱 [http/srv](https://github.com/anydb-run/api/tree/main/http/srv)。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/hix/core",
  "anydb/api/hix/wire",
  "anydb/api/http/srv",
  "anydb/icode/lib" @icode,
}
```

實作 `RpcHandler` 並掛載為 HTTP 服務：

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
      // 同一批次內的多次呼叫共用同一擷取器結果
      let user = ctx.extract(self.ext_user, _ => "guest@" + ctx.real_ip())
      let msg : String = @icode.decode(arg)
      tx.send_ok(user + ":" + msg)
    }
    2U => {
      // 宣告 writes_head 後，可安全寫入回應標頭與 Cookie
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

// 掛載到路由器並設定批次處理參數
let svc = @core.RpcService(MyApi::{ ext_user: @core.ExtKey() })
let router = @srv.Router().route(Put, "/api", svc)
```

## 介面說明

### 服務調度與設定

- `RpcHandler`：伺服器端點分發特徵，包含 `func_meta(func_id)` 與異步 `call(ctx, func_id, call_id, arg, tx)`
- `FuncMeta`：函數靜態調度原資料，含 `is_stream`、`writes_head` 與 `name` 欄位，可用 `FuncMeta::default()` 建立預設值
- `RpcConfig`：批次限制與逾時設定，包含 `batch_limit`、`max_arg_len`、`max_body_len`、`call_timeout_ms`、`stream_timeout_ms` 與 `head_barrier_timeout_ms`
- `RpcConfig::max_raw_len()`：計算包含原資料開銷在內的請求體位元組上限
- `RpcService(handler, cfg?)`：將 `RpcHandler` 包裝為 `@srv.Service`，接收 `PUT` 批次請求並串流回傳幀
- `DEFAULT_HEAD_BARRIER_TIMEOUT_MS`：寫回應標頭屏障的預設等待逾時毫秒數

### 批次情境與擷取器

- `Ctx(req, extra_li?, resp_headers?)`：單一 HTTP 批次請求共用的執行情境
- `Ctx::extract(key, loader)`：依類型化鍵 `ExtKey[T]`，在同一批次內僅執行一次 `loader` 並快取結果或錯誤
- `ExtKey()`：分配全域唯一的批次擷取器類型鍵
- `Ctx::request()` / `Ctx::headers()` / `Ctx::host()` / `Ctx::real_ip()` / `Ctx::attrs()` / `Ctx::env_get(key)`：讀取底層請求標頭、網域、解析後的客戶端 IP、請求屬性與環境變數
- `Ctx::extra(kind)` / `Ctx::captcha_answer()`：依類型位元組讀取批次擴充負載或驗證碼答案
- `Ctx::resp_headers()`：取得將在寫屏障釋放後發出的回應標頭集合
- `ClientIp` / `extract_client_ip(ctx)`：擷取經 `@mw.RealIp` 或對端地址解析的客戶端 IP，`to_string()` 轉為字串
- `SetHeader(ctx)`：提供 `set(name, value)` 與 `append(name, value)` 寫入回應標頭
- `SetCookie(ctx)`：提供 `set(attr)`、`set_max(name, value, domain?)` 與 `del(name, domain?)` 寫入 `Set-Cookie`

### 回應幀與串流傳送

- `FrameTx::send_ok(val)` / `FrameTx::send_unit_ok()`：傳送成功狀態幀與 `icode` 編碼返回值
- `FrameTx::send_err(err)`：傳送業務錯誤幀與 `icode` 編碼錯誤值
- `FrameTx::send_status(state, payload?)` / `FrameTx::send_raw_frame(state, payload)`：傳送指定協定狀態幀並自動釋放寫屏障
- `FrameTx::release_head()` / `FrameTx::is_closed()`：手動釋放寫屏障或偵測客戶端是否已中斷連線
- `StreamTx(tx)`：封裝 `FrameTx` 的服務端串流發送器，提供 `send(item)`、`send_raw(payload)` 與 `is_closed()`
- `StatusError`：提取器或輔助邏輯拋出的狀態異常，包含 `Status(@wire.State, Bytes)`、`from_state(state)`、`with_payload(state, val)` 與 `message()`
