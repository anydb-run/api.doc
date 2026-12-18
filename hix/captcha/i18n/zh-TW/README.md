# hix/captcha

針對 `hix` RPC 伺服端的點選驗證碼中間件與線協議封裝。

掛載 HTTP 路由中間件後，自動處理 `POST /captcha` 題目下發；當 RPC 處理函數呼叫 `extract_captcha` 時，從批次請求擴展負載解碼使用者點擊座標、呼叫底層核驗，並在失敗或缺失時自動下發新題目與 `Captcha` 狀態幀。

底層粒子驗證碼引擎見 [captcha](https://github.com/anydb-run/api/tree/main/captcha)，基於 Valkey/Redis 的無狀態種子儲存見 [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk)。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

掛載驗證碼中間件，並在受保護的 RPC 端點進行提取與驗證：

```moonbit
// 初始化底層驗證碼實例並掛載中間件（預設監聽 POST /captcha）
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// 在需要人機核驗的 RPC 介面內部呼叫提取器
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## 介面說明

### 中間件與提取器

- `DEFAULT_CAPTCHA_PATH`：預設的挑戰產生路由路徑 `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`：點擊答案擴展負載允許的最大位元組數
- `CaptchaLayer(cap, path?)`：實作 `@srv.Layer`，攔截 `POST <path>` 回傳 `icode` 編碼挑戰並設定 `Cache-Control: no-store`，同時為下游 RPC 注入核驗後端
- `Captcha()`：驗證碼通過標記類型
- `extract_captcha(ctx)`：從 `ctx.captcha_answer()` 解碼點擊答案並核驗（同批次僅核驗一次）；缺失或核驗失敗時產生新挑戰並拋出帶編碼負載的 `Status(Captcha, ...)`

### 線協議與編碼輔助

- `Seed16(bytes)` / `Seed16::try_new(bytes)`：定長 16 位元組驗證碼種子包裝類型
- `WireKind` / `WireRound` / `WireChallenge`：與前端 `Captcha.hix` 對齊的挑戰線協議結構體，支援 `icode_encode()` 與 `icode_decode(bytes, limit?)`
- `ClickAnswer`：前端提交的答案結構，包含 `seed` 與 `clicks` 座標陣列
- `encode_challenge(ch)`：將 `@captcha.Challenge` 轉換為 `WireChallenge` 並編碼為位元組
- `decode_click_answer(bytes)`：解碼客戶端答案並回傳 `(seed, Array[@captcha.Click])`
