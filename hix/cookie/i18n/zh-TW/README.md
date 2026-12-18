# hix/cookie

無狀態設備 Cookie（預設名 `i`）簽發、自動續期與非同步使用者身分提取中間件。

每個設備標識由 16 位元組密碼學隨機數與 3 位元組簽發天數編碼為 26 字元 base64url 字串，首次存取自動下發 `HttpOnly` 長效 Cookie，達到續期間隔後自動滾動續期，同時支援依需求懶載入使用者工作階段 ID。

如需基於公用後綴列表自動提取可註冊網域 eTLD+1 以跨子網域共享 Cookie，請搭配 [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)。

## 使用範例

於 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

設定中間件並在 RPC 處理函數中提取設備與使用者身分：

```moonbit
// 構建帶使用者身分查詢回呼的中間件
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 回傳 0UL 表示訪客，非零表示已登入使用者 ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// 於 RPC 處理函數中依需求提取（同一批次內結果自動快取）
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## 介面說明

### 中間件與網域策略

- `CookieI()`：構建預設設備 Cookie 中間件（名稱 `"i"`、僅目前網域、預設 12 天續期）
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`：構建並掛載非同步使用者身分解析回呼，後者額外接收 `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`：設定 Cookie 名稱、網域策略、`Secure` 屬性及是否信任 `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`：設定續期間隔與時鐘來源
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：為既有執行個體設定或替換非同步使用者身分解析器
- `CookieI::wrap(next)`：實作 `@srv.Layer`，將設備標識與查詢回呼注入請求屬性並依需求寫入 `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：定義 Host-Only、固定網域或自訂解析的 `Domain` 策略

### 身分提取與資料型別

- `extract_device(ctx)`：提取目前批次的 `DeviceId`，若未掛載中間件則暫時產生新標識
- `extract_guest_uid(ctx)`：呼叫設定好的查詢回呼提取 `GuestUid`（未登入為 `0`），並與 `extract_uid` 共享批次內快取
- `extract_uid(ctx)`：提取已登入使用者的 `Uid`，若查詢回傳 `0` 則拋出 `NeedSignin` 狀態錯誤
- `DeviceId`：提供 `to_bytes()`、`to_base64()`（22 字元路由鍵）、`is_new()` 與 `is_renewed()`
- `Uid` / `GuestUid`：使用者身分包裝型別，透過 `val()` 取得 `UInt64` 標識
- `CookieError`：設定驗證錯誤，包含 `BadDomain`、`BadName` 與 `message()`

### 編碼與常數輔助

- `b64url_encode(data)` / `b64url_decode(str)`：無填充 base64url 編解碼
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：網域正規化與語法驗證輔助函數
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie 預設名稱、預設續期秒數、設備標識位元組數與有效期上限常數
