# demo/app/gen

由 [hix/gen](https://github.com/anydb-run/api/tree/main/hix/gen) 為示例應用自動生成的 RPC 路由分發與參數編解碼膠水套件，請勿手動編輯。

彙總 [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) 與 [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) 中的所有公開非同步函式，提供穩定的數字函式 ID 常數、伺服端點適配器及一鍵掛載函式。

## 重新產生

修改 `demo/app/api` 下的介面定義後，執行程式碼產生器刷新本套件及前端宣告：

```bash
moon run hix/gen -- \
  --api demo/app/api \
  --gen demo/app/gen \
  --js demo/web/ui \
  --pkg-prefix anydb/api/demo/app/api
```

## 匯出介面

- `mount(router, cfg?)`：將 `PUT /todo` 與 `PUT /probe` 路由掛載到 `@srv.Router` 並傳回路由器
- `todo_service(cfg?)` / `probe_service(cfg?)`：分別建構對應分組的 `@core.RpcService` 執行個體
- `TodoHandler` / `ProbeHandler`：實作 `@core.RpcHandler` 的靜態分發器類型
- `FUNC_TODO_*` / `FUNC_PROBE_STATUS`：各遠端過程對應的 `UInt32` 函式 ID 常數
