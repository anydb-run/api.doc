# hix/cookie/psl

基於公共後綴列表的可註冊域名解析與 Cookie 域名策略擴展。

基於內建規則庫剝離多級公共後綴並校驗埠號與非法字元，為 [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) 提供跨子域自動共享 Cookie 的 `CookieDomain` 策略。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

自動提取請求的可註冊域名並共享裝置 Cookie：

```moonbit
// 自動將 api.example.com.cn 的 Cookie Domain 設為 example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// 單獨解析並校驗可註冊域名
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## 介面說明

- `auto_tld()`：返回依請求域名動態計算可註冊域名 eTLD+1 的 `@cookie.CookieDomain` 策略，遇到單標籤域名、IP 或純公共後綴時回退為 Host-Only
- `fixed(domain)`：校驗輸入是否為合法且非公共後綴的可註冊域名，通過後建構固定 `@cookie.CookieDomain`，否則拋出 `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`：解析正規化主機名稱（去除埠號、結尾句點並轉為小寫）對應的 eTLD+1，若輸入為 IP、localhost、純公共後綴或語法非法則返回 `None`
