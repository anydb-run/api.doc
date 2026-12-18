# demo/app

ネイティブおよびCloudflare Workersでの実行に対応する、クロスターゲット・フルスタック・サンプルアプリケーションのコアルーティングパッケージ。

コードジェネレーターが生成した`/todo`および`/probe`のRPCサービス、ヘルスチェックエンドポイント`/health`、クリック式CAPTCHA、デバイスCookie、リクエストボディ制限、CORS、実IP解析、およびトレースログミドルウェアを統合。

サンプルインターフェース定義は[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo)および[demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe)を、生成コードは[demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen)を参照。

## 使用例

`moon.pkg`で以下をインポート：

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ルーティングサービスを構築し、ホストHTTPサーバーにマウント：

```moonbit
// デフォルトのメモリCAPTCHAストレージを使用してサービスインスタンスを構築
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// または、カスタムCAPTCHAストレージ（例：@captcha_vk.VkCaptchaStore）を明示的に渡す
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

フルエンド統合テストを実行し、ヘルスチェック、CAPTCHA、一括RPC、ストリーミングプッシュ、およびプローブインターフェースを検証：

```bash
moon test demo/app
```

## インターフェース説明

- `DEFAULT_BODY_LIMIT`：デフォルトのリクエストボディバイト上限。1 MiBに固定
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：メモリCAPTCHAストレージを使用して完全な`@srv.Service`を構築。有効な長さのソルトが指定されない場合は自動的にランダム生成
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：`@captcha.Store`を実装した任意のストレージバックエンドでルーティングサービスを構築。ヘルスチェック、生成されたRPCルーティング、および`CaptchaLayer`、`CookieI`、`BodyLimit`、`Cors`、`RealIp`、`TraceLog`を順にマウント
- `reset_demo_state()`：サンプルのメモリ内To-Doストレージ状態をリセット（テスト分離用）
