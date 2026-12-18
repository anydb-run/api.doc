# demo/native

サンプルアプリケーションのネイティブ HTTP バックエンドのエントリポイント。バイナリ RPC インターフェースのルーティング、認証コードエンドポイント、およびネイティブプロセスの運用・保守パラメータをサポート（静的ファイルのホスティングは行いません）。

サービス起動時に [demo/db](https://atomgit.com/anydb/api/tree/main/demo/db) を呼び出して検出フックを登録し、ネイティブ環境下で [demo/cf](https://atomgit.com/anydb/api/tree/main/demo/cf) と同一の PostgreSQL および Valkey のフェイルオーバー検出ロジックを実行する。

フロントエンドの共同デバッグ（`Captcha.hix` など）を行う場合は、`~/rs/any/webc` で `bun dev` を実行し、デフォルトで `18762` ポートをリッスンする本バックエンドサービスと組み合わせて使用してください。

## 設定項目

環境変数でリッスンアドレスとバックエンド接続先を制御します：

- `HOST` と `PORT`：リッスンホストとポート。デフォルトは `127.0.0.1` と `18762`

- `PG_URL` と `VK_URL`：任意の PostgreSQL / Valkey 接続文字列。カンマ区切りで複数のピアノードアドレスを指定可能

- `REUSE_PORT` と `PIN_CPU`：ポート再利用スイッチおよびCPUピン留めコア番号

- `CTRL_UDS` と `READY_FILE`：制御ソケットパスおよび接続完了通知ファイル。テストスクリプトがサービスの起動を同期的に待機するために使用

## ビルドとテスト

```sh
# ネイティブバックエンドをコンパイルして起動（デフォルトで http://127.0.0.1:18762 をリッスン）
moon run --target native demo/native

# demo/native と demo/cf を網羅するエンドツーエンドテストを実行
bun test ./demo/test.js
```
