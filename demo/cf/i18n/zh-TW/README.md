# demo/cf

基於 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) 在 Cloudflare Workers Wasm-GC 上執行的二進位 RPC 與驗證碼介面後端範例，並透過 `cloudflare:sockets` 探測 PostgreSQL 與 Valkey 節點（不託管靜態檔案）。

動態請求經由非 JSPI 回調橋接進入 MoonBit 協程，實現與原生入口一致的業務路由及多節點故障切換。

前端聯調（如 `Captcha.hix`）請在 `~/rs/any/webc` 執行 `bun dev`，並搭配預設監聽 `18762` 端口的 `bun demo/cf/dev.js` 使用。

## 架構與複用

- 跨目標探針適配庫 [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)：封裝 `PG_URL` 與 `VK_URL` 解析及多節點探測邏輯，供本範例與 [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) 共同呼叫
- 入口黏合層 [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)：模組初始化時註冊 `@cf_sock.init_cf_sockets()`、`@demo_db.register()` 與路由工廠，並向宿主匯出 `cf_on` 與 `http_start`
- 套接字橋接入口 [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js)：在純 HTTP 橋接基礎上掛載 `cloudflare:sockets`，由 [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) 直接轉發請求至橋接層
- 公共指令碼與測試輔助：[demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) 負責二進位幀編解碼與函數識別解析，[demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) 組裝 `workerd` 執行目錄，[tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) 提供本機模擬服務

## 效能與體積優化

- 內聯 SIMD128 指令：[buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) 在 `wasm` 與 `wasm-gc` 目標啟用 [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm)，借助 `@simd` 向量指令加速緩衝區位元組檢索
- 統一優化預設：[tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) 與 [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) 維護 Cloudflare Workers 支援的功能集，並由 [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) 與 [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) 預設啟用
- 發布裁減與除錯平衡：Release 構建啟用 `--closed-world`、`--type-finalizing`、`--type-merging`、`--optimize-casts`、`--gufa-optimizing`、`-Oz` 與 `--strip-*` 剝離除錯段；Debug 構建使用 `-O1 -g` 保留除錯符號，指令碼支援 `--opt` 覆寫最佳化等級
- 連結期字串最佳化：[demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) 開啟 `use-js-builtin-string` 與 `imported-string-constants`，搭配 `wasm_esm_integration_builtins` 縮減字串橋接體積

## 設定說明

- 目標 Worker 名稱：在本地 `demo/cf/conf/cf/CF.js` 匯出 `CF_NAME`，或透過環境變數 `CF_WORKER_NAME` 覆寫，未設定時回退至 [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js)
- 介面憑證：在 `~/.config/token/cf.js` 匯出 `CF_TOKEN` 與 `CF_ID`
- 資料庫與快取偵測：在 `demo/cf/conf/cf/env.js` 或環境變數設定 `PG_URL`、`VK_URL`，多個對等節點使用英文逗號分隔，[tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) 會將其識別為 `secret_text` 上傳綁定

```sh
# 多節點連接字串範例
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## 執行與部署

```sh
# 執行涵蓋 demo/native 與 demo/cf 的端到端測試（驗證 SIMD128、RPC、驗證碼與故障切換）
bun test ./demo/test.js

# 啟動本地 workerd 開發服務（預設監聽 http://127.0.0.1:18762）
bun demo/cf/dev.js

# 分別以 Debug 與 Release 最佳化等級編譯產物
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# 打包最佳化、上傳部署到 Cloudflare Workers 並執行線上校驗
bun demo/cf/dist.js
```
