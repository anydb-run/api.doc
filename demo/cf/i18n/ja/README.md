# demo/cf

[hix/core](https://github.com/anydb-run/api/tree/main/hix/core) をベースに、Cloudflare Workers の Wasm-GC 上でバイナリ RPC と CAPTCHA インターフェースを動作させるバックエンドのサンプル。`cloudflare:sockets` を介して PostgreSQL と Valkey のノードを検出します（静的ファイルはホストしません）。

動的リクエストは非 JSPI コールバックブリッジを介して MoonBit コルーチンに入り、ネイティブエントリと一致するビジネスルーティングおよびマルチノードのフェイルオーバーを実現します。

フロントエンドの共同デバッグ（例：`Captcha.hix`）は、`~/rs/any/webc` で `bun dev` を実行し、デフォルトで `18762` ポートをリッスンする `bun demo/cf/dev.js` と組み合わせて使用してください。

## アーキテクチャと再利用

- マルチターゲット対応のプローブ適応ライブラリ [demo/db](https://github.com/anydb-run/api/tree/main/demo/db)：`PG_URL` と `VK_URL` の解析およびマルチノード検出ロジックをカプセル化し、本サンプルと [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) で共通利用する。
- エントリのグルーコード [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt)：モジュール初期化時に `@cf_sock.init_cf_sockets()`、`@demo_db.register()`、およびルーティングファクトリを登録し、ホストに `cf_on` と `http_start` をエクスポートする。
- ソケットブリッジエントリ [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js)：純粋な HTTP ブリッジを基盤に `cloudflare:sockets` をマウントし、[demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) がリクエストをブリッジ層に直接転送
- 共通スクリプトとテスト補助：[demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) がバイナリフレームのエンコード/デコードと関数識別子の解析を担当、[demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) が `workerd` の実行ディレクトリを構築、[tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) がローカル模擬サービスを提供する。

## 性能とサイズ最適化

- SIMD128 命令のインライン化：[buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) が `wasm` と `wasm-gc` ターゲットで [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) を有効化し、`@simd` ベクトル命令によりバッファのバイト検索を高速化する。
- 統一最適化プリセット：[tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) と [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) が Cloudflare Workers 対応の機能セットを管理し、[wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) と [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) においてデフォルトで有効化される。
- リリース時の軽量化とデバッグのバランス：Release ビルドでは `--closed-world`、`--type-finalizing`、`--type-merging`、`--optimize-casts`、`--gufa-optimizing`、`-Oz`、`--strip-*` を有効にしてデバッグセクションを除去する。Debug ビルドでは `-O1 -g` を使用してデバッグシンボルを保持し、スクリプトは `--opt` で最適化レベルを上書き可能。
- リンク時の文字列最適化：[demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) で `use-js-builtin-string` と `imported-string-constants` を有効化し、`wasm_esm_integration_builtins` と組み合わせることで文字列ブリッジのサイズを削減する。

## 設定

- ターゲット Worker 名：ローカル `demo/cf/conf/cf/CF.js` で `CF_NAME` をエクスポートするか、環境変数 `CF_WORKER_NAME` で上書き。未設定の場合は [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) にフォールバックする。
- インターフェース認証情報：`~/.config/token/cf.js` で `CF_TOKEN` と `CF_ID` をエクスポートする。
- DBとキャッシュの検出：`demo/cf/conf/cf/env.js` または環境変数で `PG_URL`、`VK_URL` を設定し、複数の同等ノードは英字コンマで区切ります。[tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) がこれを `secret_text` として認識し、アップロードしてバインドします

```sh
# 複数ノード接続文字列の例
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## 実行とデプロイ

```sh
# demo/native と demo/cf をカバーするエンドツーエンドテストを実行（SIMD128、RPC、CAPTCHA、フェイルオーバーを検証）
bun test ./demo/test.js

# ローカルの workerd 開発サーバーを起動（デフォルトで http://127.0.0.1:18762 をリッスン）
bun demo/cf/dev.js

# Debug と Release の最適化レベルでそれぞれビルド
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# パッケージ化・最適化を行い、Cloudflare Workers にアップロード・デプロイしてオンライン検証を実行
bun demo/cf/dist.js
```
