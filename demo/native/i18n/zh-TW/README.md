# demo/native

範例應用的原生 HTTP 後端入口，提供二進位 RPC 介面路由、驗證碼端點以及原生程序維運參數支援（不託管靜態檔案）。

服务在启动时调用 [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) 注册探测钩子，从而在原生环境下运行与 [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) 一致的 PostgreSQL 与 Valkey 故障切换探测逻辑。

前端聯調（如 `Captcha.hix`）請在 `~/rs/any/webc` 執行 `bun dev`，搭配預設監聽 `18762` 埠的此後端服務使用。

## 配置項目

透過環境變數控制監聽位址與後端連接目標：

- `HOST` 與 `PORT`：監聽主機與埠，預設為 `127.0.0.1` 與 `18762`

- `PG_URL` 與 `VK_URL`：可選的 PostgreSQL / Valkey 連接字串，支援以逗號分隔多個對等節點地址

- `REUSE_PORT` 與 `PIN_CPU`：埠複用開關及 CPU 綁核編號

- `CTRL_UDS` 與 `READY_FILE`：控制套接字路徑及就緒埠通知檔案，供測試腳本同步等待服務啟動

## 建置與測試

```sh
# 編譯並啟動原生後端（預設監聽 http://127.0.0.1:18762）
moon run --target native demo/native

# 執行涵蓋 demo/native 與 demo/cf 的端到端測試
bun test ./demo/test.js
```
