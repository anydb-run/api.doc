# hix/captcha

`hix` RPCサーバー向けのクリック認証ミドルウェアとワイヤープロトコル実装。

HTTPルーティングミドルウェアをマウントすると、`POST /captcha` による問題配信を自動処理します。RPC処理関数が `extract_captcha` を呼び出す際、一括リクエストの拡張ペイロードからユーザーのクリック座標をデコードし、基盤の検証を呼び出します。検証に失敗した場合やデータが欠落している場合は、自動的に新しい問題と `Captcha` ステータスフレームを配信します。

基盤となる粒子認証エンジンは [captcha](https://github.com/anydb-run/api/tree/main/captcha) を参照してください。Valkey/Redis を利用したステートレスなシード保存については [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) を参照してください。

## 使用例

`moon.pkg` で以下をインポートします：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

認証ミドルウェアをマウントし、保護されたRPCエンドポイントで検証情報を抽出します：

```moonbit
// 基盤の認証インスタンスを初期化し、ミドルウェアをマウントします（デフォルトでは POST /captcha をリッスン）
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// 人間と機械の区別検証が必要なRPCインターフェース内で、抽出器を呼び出します
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## インターフェース説明

### ミドルウェアと抽出器

- `DEFAULT_CAPTCHA_PATH`：デフォルトのチャレンジ生成ルーティングパス `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`：クリック回答の拡張ペイロードで許容される最大バイト数
- `CaptchaLayer(cap, path?)`：`@srv.Layer` を実装し、`POST <path>` をインターセプトして `icode` 符号化されたチャレンジを返し、`Cache-Control: no-store` を設定します。同時に、下流のRPCに検証バックエンドを注入します
- `Captcha()`：認証通過を示すマーカ型
- `extract_captcha(ctx)`：`ctx.captcha_answer()` からクリック回答をデコードし、検証します（同一バッチ内では1回のみ検証）。データが欠落している場合や検証に失敗した場合は、新しいチャレンジを生成し、符号化されたペイロードを含む `Status(Captcha, ...)` をスローします

### ワイヤープロトコルと符号化補助

- `Seed16(bytes)` / `Seed16::try_new(bytes)`：固定長16バイトの認証シードをラップする型
- `WireKind` / `WireRound` / `WireChallenge`：フロントエンドの `Captcha.hix` と整合するチャレンジのワイヤープロトコル構造体。`icode_encode()` と `icode_decode(bytes, limit?)` をサポートします
- `ClickAnswer`：フロントエンドから送信される回答構造。`seed` と `clicks` 座標配列を含みます
- `encode_challenge(ch)`：`@captcha.Challenge` を `WireChallenge` に変換し、バイト列に符号化します
- `decode_click_answer(bytes)`：クライアントからの回答をデコードし、`(seed, Array[@captcha.Click])` を返します
