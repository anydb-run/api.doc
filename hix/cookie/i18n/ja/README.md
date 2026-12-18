# hix/cookie

ステートレスデバイスCookie（デフォルト名 `i`）の発行、自動更新、および非同期ユーザー識別情報抽出ミドルウェア。

各デバイス識別子は、16バイトの暗号学的乱数と3バイトの発行日数エンコードを組み合わせた26文字のbase64url文字列で構成されます。初回アクセス時に `HttpOnly` 属性付きの長期Cookieが自動的に発行され、更新間隔に達すると自動的にローリング更新されます。また、必要に応じてユーザーセッションIDの遅延読み込みをサポートします。

公開サフィックスリストに基づいて登録可能なドメインeTLD+1を自動的に抽出し、サブドメイン間でCookieを共有する場合は、[hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) を併用してください。

## 使用例

`moon.pkg` でインポートします：

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ミドルウェアを設定し、RPC処理関数内でデバイスとユーザーの識別情報を抽出します：

```moonbit
// ユーザー識別情報取得コールバック付きのミドルウェアを構築
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0ULを返す場合は訪問者、0以外を返す場合はログイン済みユーザーID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC処理関数内で必要に応じて抽出（同一バッチ内では結果が自動的にキャッシュされる）
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## インターフェース説明

### ミドルウェアとドメインポリシー

- `CookieI()`：デフォルトのデバイスCookieミドルウェアを構築（名称 `"i"`、現在のドメインのみ、デフォルト更新期間12日）
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`：非同期ユーザー識別情報解析コールバックを構築・アタッチ。後者は `@srv.Request` を追加で受け取ります。
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`：Cookieの名称、ドメインポリシー、`Secure` 属性、および `X-Forwarded-Host` の信頼設定を構成。
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`：更新間隔とクロックソースを設定。
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：既存インスタンスに非同期ユーザー識別情報解析器を設定または置換。
- `CookieI::wrap(next)`：`@srv.Layer` を実装し、デバイス識別子と取得コールバックをリクエスト属性に注入し、必要に応じて `Set-Cookie` を書き込みます。
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：Host-Only、固定ドメイン、またはカスタム解析の `Domain` ポリシーを定義。

### 識別情報抽出とデータ型

- `extract_device(ctx)`：現在のバッチの `DeviceId` を抽出。ミドルウェアがアタッチされていない場合は、一時的に新しい識別子を生成します。
- `extract_guest_uid(ctx)`：設定済みの取得コールバックを呼び出して `GuestUid` を抽出（未ログインの場合は `0`）。`extract_uid` とバッチ内キャッシュを共有します。
- `extract_uid(ctx)`：ログイン済みユーザーの `Uid` を抽出。取得結果が `0` の場合は `NeedSignin` ステータスエラーをスローします。
- `DeviceId`：`to_bytes()`、`to_base64()`（22文字のルーティングキー）、`is_new()`、`is_renewed()` を提供。
- `Uid` / `GuestUid`：ユーザー識別情報のラッパー型。`val()` を通じて `UInt64` 識別子を取得。
- `CookieError`：構成検証エラー。`BadDomain`、`BadName`、および `message()` を含む。

### 符号化と定数補助

- `b64url_encode(data)` / `b64url_decode(str)`：パディングなしのbase64url符号化・復号。
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：ドメインの正規化と構文検証の補助関数。
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookieのデフォルト名、デフォルト更新秒数、デバイス識別子のバイト数、および有効期限上限の定数。
