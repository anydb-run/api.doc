# http/bench

HTTP 協議基礎組件、中間件管線與 HTTP/1.1 管線化服務微基準套件，量測請求頭解析、路由分發與記憶體管道連接處理耗時。

涵蓋 [http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw) 與 [http/h1](https://github.com/anydb-run/api/tree/main/http/h1)，真實環回 TCP 對比見 [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp)。

## 運行方式

在 Native 或 Wasm-GC 下運行記憶體級 HTTP 微基準：

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

一鍵運行 Native、Wasm-GC 微基準與環回 TCP 對照測試：

```bash
bun ./http/bench/script/run.js
```

## 評測項目

- `headers_get_set_64`：`Headers` 大小寫不敏感查詢、設定與刪除操作
- `cookie_get_multi_64`：`@base.cookie_get` 從多鍵值對 `Cookie` 請求頭提取指定欄位
- `router_mw_put_16`：`Router` 經過 `Cors`、`RealIp` 與 `TraceLog` 中間件棧的 `PUT` 路由分發
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` 在記憶體管道上的 HTTP/1.1 管線化 `GET` 與 `PUT` 請求處理
