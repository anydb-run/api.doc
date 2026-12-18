# http/bench/tcp

HTTP/1.1 ループバック TCP サーバーのスループット比較ベンチマーク。同一ローカルループバック環境での並行ロードテストにおいて、自社開発の [http/h1](https://github.com/anydb-run/api/tree/main/http/h1) と公式 `moonbitlang/core/async/http` のサーバー側パフォーマンスを比較します。

メモリレベルのマイクロベンチマークについては [http/bench](https://github.com/anydb-run/api/tree/main/http/bench) を参照してください。

## 実行方法

このベンチマークは Native ターゲットのみをサポートしており、直接実行するか、集計スクリプトを通じてスループットの比較結果を出力できます：

```bash
moon run --release --target native http/bench/tcp
bun ./http/bench/script/run.js
```

## 評価項目

- `tcp_get_c1_300`：単一の永続接続で `GET /health` リクエストを連続送信
- `tcp_get_c16_1600`：複数並列永続接続で `GET /health` リクエストを送信
- `tcp_put128_c16_1600`：複数並列永続接続で 128 バイトのペイロードを含む `PUT /echo` エコーリクエストを送信
