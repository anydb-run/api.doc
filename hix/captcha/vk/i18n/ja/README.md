# hix/captcha/vk

Redis / Valkey を基盤とするステートレスなクリック認証コードのシード格納バックエンド。

[captcha](https://github.com/anydb-run/api/tree/main/captcha) の `Store` トレイトを実装し、発行済みチャレンジの16進数シードを TTL 付きキーとして Valkey または Redis に書き込み、検証時にリプレイ防止のためアトミック削除を実行します。マルチインスタンスサービスや Cloudflare Workers でのステートレスデプロイに適用できます。

認証コードミドルウェアと Wire Protocol のカプセル化については [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) を、Valkey クライアントについては [vk](https://github.com/anydb-run/api/tree/main/vk) を参照してください。

## 使用例

`moon.pkg` で以下をインポートします：

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` を実装した任意のクライアントインスタンスを渡してストレージを構築し、認証コードサービスに接続します：

```moonbit
// Valkey クライアントまたは Peer クライアントを使用してストレージを構築します（デフォルトのキープレフィックスは "cap:"）
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## インターフェース説明

- `VkCaptchaStore(exec, prefix?)`：`@vk_client.Executor` を基盤とする認証コードストレージを構築します。デフォルトのキープレフィックスは `"cap:"` です。
- `Store::put(seed, ttl_s~)`：`SET <prefix><hex_seed> 1 EX <ttl_s>` を実行して検証待ちのシードを書き込みます。
- `Store::del(seed)`：`DEL <prefix><hex_seed>` を実行してシードを消費し、存在したかどうかを返します。基盤の転送またはプロトコルの例外はすべて `StoreError` に変換されます。
