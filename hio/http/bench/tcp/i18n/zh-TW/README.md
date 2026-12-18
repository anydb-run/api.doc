# http/bench/tcp

HTTP/1.1 迴圈 TCP 伺服器吞吐量對比基準，在同一本機迴圈並發壓力測試下，對比自研 [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) 與官方 `moonbitlang/core/async/http` 伺服端的效能。

記憶體層級微基準請見 [http/bench](https://github.com/anydb-run/api/tree/main/http/bench)。

## 執行方式

本基準僅支援 Native 目標，可直接執行或透過彙總腳本輸出吞吐量對比：

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## 評測項目

- `tcp_get_c1_300`：單一持續連線連續請求 `GET /health`
- `tcp_get_c16_1600`：多路並發持續連線請求 `GET /health`
- `tcp_put128_c16_1600`：多路並發持續連線傳送 128 位元組負載的 `PUT /echo` 回顯請求
