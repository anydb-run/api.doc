# http/bench

HTTPプロトコル基本コンポーネント、ミドルウェアパイプライン、HTTP/1.1パイプライン化サービス用のマイクロベンチマークスイート。リクエストヘッダー解析、ルーティング配信、メモリパイプ接続処理の所要時間を測定する。

[http/base](https://github.com/anydb-run/api/tree/main/http/base)、[http/srv](https://github.com/anydb-run/api/tree/main/http/srv)、[http/mw](https://github.com/anydb-run/api/tree/main/http/mw)、[http/h1](https://github.com/anydb-run/api/tree/main/http/h1) をカバー。実際のループバックTCPとの比較は [http/bench/tcp](https://github.com/anydb-run/api/tree/main/http/bench/tcp) を参照。

## 実行方法

Native または Wasm-GC 環境でメモリレベルの HTTP マイクロベンチマークを実行：

```bash
moon run --release --target native http/bench
moon run --release --target wasm-gc http/bench
```

Native・Wasm-GC マイクロベンチマークとループバック TCP 比較テストを一括実行：

```bash
bun ./http/bench/script/run.js
```

## 評価項目

- `headers_get_set_64`：`Headers` の大小文字を無視したクエリ・設定・削除操作
- `cookie_get_multi_64`：`@base.cookie_get` による複数キーバリューの `Cookie` リクエストヘッダーからの指定フィールド抽出
- `router_mw_put_16`：`Router` が `Cors`・`RealIp`・`TraceLog` ミドルウェアスタックを経由する `PUT` ルーティング配信
- `h1_pipe_get_20` / `h1_pipe_put_10`：`@h1.serve_conn` によるメモリパイプライン上の HTTP/1.1 パイプライン化 `GET`・`PUT` リクエスト処理
