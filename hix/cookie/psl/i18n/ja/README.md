# hix/cookie/psl

パブリックサフィックスリストに基づく登録可能なドメインの解析と Cookie ドメインポリシーの拡張。

組み込みルールライブラリに基づき多階層のパブリックサフィックスを除去し、ポートと不正文字を検証して、[hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) に対してサブドメインをまたいだ Cookie の自動共有を実現する `CookieDomain` ポリシーを提供します。

## 使用例

`moon.pkg` で以下をインポートします：

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

リクエストの登録可能なドメインを自動抽出し、デバイスの Cookie を共有します：

```moonbit
// api.example.com.cn の Cookie Domain を自動的に example.com.cn に設定
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// 登録可能なドメインを個別に解析・検証
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## インターフェース説明

- `auto_tld()`：リクエストドメインに基づき動的に計算された登録可能なドメイン（eTLD+1）の `@cookie.CookieDomain` ポリシーを返し、シングルラベルドメイン、IP、または純粋なパブリックサフィックスの場合は Host-Only にフォールバック
- `fixed(domain)`：入力が有効でかつパブリックサフィックスではない登録可能なドメインであるか検証し、通過した場合は固定の `@cookie.CookieDomain` を構築、そうでない場合は `@cookie.CookieError::BadDomain` をスロー
- `registrable_domain(host)`：正規化されたホスト名（ポートと末尾のドットを除去し小文字に変換）に対応する eTLD+1 を解析し、入力が IP、localhost、純粋なパブリックサフィックス、または構文が不正な場合は `None` を返す
