# log

クロスプラットフォーム対応の構造化ログライブラリ（`native`、`wasm`、`wasm-gc`、`js` をサポート）。内部パッケージへの依存はゼロ。所要時間はミリ秒単位で統一し、小数点以下1桁を保持（例：`ms=0.3`）。モジュールスコープによるフィルタリング、低速リクエスト/低速クエリのログレベルの警告への自動引き上げに対応し、HTTP、`hix` RPC、PostgreSQL、Valkey とシームレスに統合します。

## 主な特徴

- **クロスプラットフォームで安全な出力**：`native`/`js` はデフォルトで標準出力に出力し、`wasm`/`wasm-gc` はデフォルトで空実装（`spectest` インポートの導入を回避）。Cloudflare Workers 環境では [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) がホストの `console.debug`/`log`/`warn`/`error` を自動的にマウントします。
- **所要時間フォーマットの統一（ms、小数点以下1桁）**：`@exec.now_us()` と `@log.us_to_ms(...)` によりマイクロ秒精度の単調な所要時間を計測し、`@log.ms` と `format_ms` で小数点以下1桁のミリ秒値（例：`ms=0.3`、`ms=12.0`）に統一してレンダリングします。
- **2つのフォーマットに対応**：人間が読みやすい `Text`（`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`）と、単一行の `Json`（`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`）をサポートします。
- **スコープ別レベルと低速しきい値**：グローバルな `Level`（`Debug` / `Info` / `Warn` / `Error` / `Off`）、`set_scope_level` によるスコープ別制御、および `set_slow_ms` または環境変数による設定（`LOG_LEVEL`、`LOG_FORMAT`、`LOG_MAX_LEN`、`LOG_SLOW_MS`、`LOG_HTTP_SLOW_MS`、`LOG_RPC_SLOW_MS`、`LOG_PG_SLOW_MS`、`LOG_VK_SLOW_MS`）をサポートします。
- **全経路にわたる自動計測**：
  - **HTTP**：`@mw.TraceLog::with_log()` が `[http]` リクエストのメソッド（`GET`/`PUT`/`POST` など）、パス、クエリ文字列、ステータスコード、`ok`、クライアント IP、所要時間 `ms` を自動記録します。
  - **`hix` RPC**：`@core.RpcConfig::default().with_log()` と `hix/gen` の組み合わせにより、`[rpc]` の関数名、呼び出し ID、デコード済みのリクエストパラメータ（`#derive(Debug)`）、レスポンスの状態とステータスコード、ビジネスエラー、`ok`、所要時間 `ms` を自動記録します。
  - **PostgreSQL**：`@pg` が `[pg]` のノード、データベース名、SQL、パラメータリスト、`ok`、エラー、所要時間 `ms` を自動記録します。
  - **Valkey**：`@vk` が `[vk]` のノード、コマンドまたはパイプラインの概要、パラメータ（`AUTH` と `HELLO ... AUTH` のパスワードを自動的に `"***"` にマスキング）、`ok`、エラー、所要時間 `ms` を自動記録します。

## クイックスタート

```moonbit
// コードで初期化（デフォルトレベルは Off。テストやベンチマークへの影響を回避）
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// または環境変数から初期化（例：LOG_LEVEL=info LOG_FORMAT=json）
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
