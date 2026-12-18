# log

跨平台結構化日誌庫（支援 `native`、`wasm`、`wasm-gc`、`js`），零內部套件依賴，耗時統一以毫秒為單位並保留一位小數（如 `ms=0.3`），支援依模組作用域篩選、慢請求/慢查詢自動升級警報，並與 HTTP、`hix` RPC、PostgreSQL 和 Valkey 無縫整合。

## 核心功能

- **跨平台安全輸出**：`native`/`js` 預設輸出至標準輸出，`wasm`/`wasm-gc` 預設為空實作（避免引入 `spectest` 匯入）；在 Cloudflare Workers 下由 [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) 自動掛載主機的 `console.debug`/`log`/`warn`/`error`。
- **統一耗時格式（ms，保留一位小數）**：借助 `@exec.now_us()` 與 `@log.us_to_ms(...)` 擷取微秒級單調耗時，由 `@log.ms` 與 `format_ms` 統一呈現為保留一位小數的毫秒值（如 `ms=0.3`、`ms=12.0`）。
- **雙格式支援**：支援人類可讀的 `Text`（`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`）與單行 `Json`（`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`）。
- **作用域級別與慢閾值**：支援全域 `Level`（`Debug` / `Info` / `Warn` / `Error` / `Off`）、`set_scope_level` 分域控制，以及 `set_slow_ms` 或環境變數設定（`LOG_LEVEL`、`LOG_FORMAT`、`LOG_MAX_LEN`、`LOG_SLOW_MS`、`LOG_HTTP_SLOW_MS`、`LOG_RPC_SLOW_MS`、`LOG_PG_SLOW_MS`、`LOG_VK_SLOW_MS`）。
- **全鏈路自動打點**：
  - **HTTP**：`@mw.TraceLog::with_log()` 自動記錄 `[http]` 請求方法（`GET`/`PUT`/`POST` 等）、路徑、查詢字串、狀態碼、`ok`、客戶端 IP 與耗時 `ms`。
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()` 配合 `hix/gen` 自動記錄 `[rpc]` 函數名、呼叫 ID、解碼後的請求參數（`#derive(Debug)`）、回應狀態與狀態碼、業務錯誤、`ok` 與耗時 `ms`。
  - **PostgreSQL**：`@pg` 自動記錄 `[pg]` 節點、庫名、SQL、參數清單、`ok`、錯誤與耗時 `ms`。
  - **Valkey**：`@vk` 自動記錄 `[vk]` 節點、命令或流水線摘要、參數（自動對 `AUTH` 與 `HELLO ... AUTH` 密碼去識別化為 `"***"`）、`ok`、錯誤與耗時 `ms`。

## 快速上手

```moonbit
// 程式碼初始化（預設級別為 Off，避免影響測試與基準）
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// 或從環境變數初始化（例如 LOG_LEVEL=info LOG_FORMAT=json）
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
