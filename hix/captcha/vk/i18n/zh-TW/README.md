# hix/captcha/vk

基於 Redis / Valkey 的無狀態點擊驗證碼種子儲存後端。

實現 [captcha](https://github.com/anydb-run/api/tree/main/captcha) 的 `Store` 特徵，將已簽發挑戰的十六進位種子以帶 TTL 的鍵寫入 Valkey 或 Redis，並在核驗時執行原子刪除以防止重放，適用於多實例服務與 Cloudflare Workers 無狀態部署。

驗證碼中間件與線協議封裝請見 [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha)，Valkey 客戶端請見 [vk](https://github.com/anydb-run/api/tree/main/vk)。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

傳入任意實現 `@vk_client.Executor` 的客戶端實例，建立儲存並接入驗證碼服務：

```moonbit
// 使用 Valkey 客戶端或 Peer 客戶端建立儲存（預設鍵前綴為 "cap:"）
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## 介面說明

- `VkCaptchaStore(exec, prefix?)`：建立基於 `@vk_client.Executor` 的驗證碼儲存，預設鍵前綴為 `"cap:"`
- `Store::put(seed, ttl_s~)`：執行 `SET <prefix><hex_seed> 1 EX <ttl_s>`，寫入待核驗的種子
- `Store::del(seed)`：執行 `DEL <prefix><hex_seed>`，消費種子並回傳是否存在；底層傳輸或協議異常一律轉換為 `StoreError`
