# hix/bench

`hix` RPC 框架微基準與端到端排程效能測試套件，涵蓋線協定編解碼、Cookie 編碼與伺服器端並行請求分派，並與 Rust 原生 `hix` 參考實作對比。

核心元件見 [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)、[hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) 與 [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)。

## 執行方式

在 Native 或 Wasm-GC 環境下執行 release 基準：

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

執行 Native、Wasm-GC 與 Rust 對照組全套基準並輸出彙總：

```bash
bun ./hix/bench/script/run.js
```

## 評測項目

- `frame_encode_16` / `frame_encode_into_16`：批次回應框架獨立編碼與緩衝區複用編碼
- `frame_decode_16` / `frame_decode_view_16`：批次回應框架全量解碼與零拷貝檢視遍歷
- `call_li_roundtrip_8`：`CallLi` 批次請求 `icode` 編解碼與參數驗證往返
- `b64url_roundtrip_64`：裝置 Cookie 的 base64url 編解碼吞吐量
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`：單次一元呼叫、並行批次呼叫與伺服器端串流推送端到端排程
- `cookie_i_existing`：掛載 `CookieI` 中介層並攜帶合法裝置 Cookie 的完整 RPC 鏈路耗時
