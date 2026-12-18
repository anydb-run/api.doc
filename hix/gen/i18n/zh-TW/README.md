# hix/gen

`hix` RPC 代碼產生器，從伺服器端 API 原始碼自動產生 MoonBit 路由分發代碼與前端 JS/TS 呼叫骨架。

掃描指定資料夾下的 MoonBit `pub async fn` 介面與 `#icode._` 資料類型，自動分配並持久化穩定的數字函數 ID（保留已刪除函數佔位符），同時產出 `icode` 編解碼器、伺服器端 `RpcHandler` 適配器與前端類型宣告。

伺服器端執行階段請參見 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)，協定定義請參見 [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire)。

## 執行方式

該工具僅在 Native 目標建置並執行，透過命令列參數指定掃描資料夾與輸出路徑：

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

常用命令列參數說明：

- `--api <dir>`：待掃描的 API 分組根資料夾，預設為 `api`
- `--gen <dir>`：產生的 MoonBit 分發代碼輸出資料夾，預設為 `gen`
- `--js <dir>`：產生的 JS 與 `.d.ts` 客戶端代碼資料夾，預設為 `web/ui`
- `--pkg-prefix <mod/path>`：API 分組套件的完整模組字首（必填，例如 `anydb/api/demo/app/api`）
- `--write-pkg`：強制覆寫 `<gen>/moon.pkg`（預設僅在該檔案不存在時建立）
- `-h` / `--help`：印出命令列用法說明

## 掃描規範與產物

### 識別的參數角色

產生器根據 `pub async fn` 的參數類型自動注入執行階段上下文或解碼線上參數：

- `@core.Ctx` / `@core.SetCookie` / `@core.SetHeader`：注入請求上下文與回應標頭/Cookie 寫入句柄（宣告 `SetCookie` 或 `SetHeader` 時自動標記 `writes_head: true`）
- `@core.StreamTx[T]`：標記函數為串流端點（`is_stream: true`）並包裝串流發送器
- `@cookie.DeviceId` / `@cookie.Uid` / `@cookie.GuestUid` / `@captcha.Captcha` / `@core.ClientIp`：按需注入非同步擷取器並產生前端對應的鑑權或驗證碼綁定
- 其餘一般參數：依線上輸入參數處理並產生對應的 `icode` 解碼器

### 產生檔案說明

- `<api>/<group>/*.icode.mbt`：為 API 原始碼中標記 `#icode._` 的類型產生編解碼器
- `<gen>/func.mbt`：持久化 `FUNC_<GROUP>_<FUNC>` 常數映射與 `// removed: ...` 歷史佔位註解
- `<gen>/<group>.mbt` 與 `<gen>/<group>.icode.mbt`：各分組的 `RpcHandler` 實作、服務建構器與多參數解碼器
- `<gen>/mount.mbt` 與 `<gen>/moon.pkg`：一鍵掛載所有 `PUT /<group>` 路由的 `mount` 函數及套件依賴清單
- `<js>/<Group>.hix/api.js` 與 `api.d.ts`：依分組輸出的前端 `icode` 編解碼與呼叫介面
