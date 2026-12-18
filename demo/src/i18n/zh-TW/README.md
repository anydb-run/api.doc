# demo/app

跨目標全棧範例應用的核心路由組裝套件，支援 Native 與 Cloudflare Workers 執行。

整合代碼產生器所產出的 `/todo` 與 `/probe` RPC 服務、健康檢查端點 `/health`、點選式驗證碼、裝置 Cookie、請求體限流、CORS、真實 IP 解析與鏈路日誌中間件。

範例介面定義請參閱 [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) 與 [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)，產出代碼請參閱 [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

建立路由服務並掛載至宿主 HTTP 伺服器：

```moonbit
// 使用預設的記憶體驗證碼儲存建立服務實例
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// 或顯式傳入自訂驗證碼儲存（例如 @captcha_vk.VkCaptchaStore）
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

執行全端整合測試，驗證健康檢查、驗證碼、批次 RPC、串流推送與探測介面：

```bash
moon test demo/app
```

## 介面說明

- `DEFAULT_BODY_LIMIT`：預設請求體位元組上限，固定為 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：使用記憶體驗證碼儲存建立完整 `@srv.Service`，未提供符合長度規範的鹽值時自動隨機產生
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：使用任意實作 `@captcha.Store` 的儲存後端建立路由服務，依序掛載健康檢查、產出的 RPC 路由以及 `CaptchaLayer`、`CookieI`、`BodyLimit`、`Cors`、`RealIp`、`TraceLog`
- `reset_demo_state()`：重置範例記憶體中的待辦事項儲存狀態（用於測試隔離）
