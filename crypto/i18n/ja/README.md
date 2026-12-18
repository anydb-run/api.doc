# crypto

MoonBit のみで実装された暗号プリミティブとランダムバイト拡張ライブラリ。Native と Wasm-GC の両ターゲットに対応し、ランタイムに組み込まれた暗号化バインディングへの依存はありません。

SHA-256、SHA-1、HMAC-SHA256、PBKDF2-HMAC-SHA256、MD5、および定時比較をカバーし、PostgreSQL の SCRAM-SHA-256 / MD5 認証およびダイジェストエンコードの要件を満たします。ランダムバイトは Native 側ではプラットフォームの暗号化インターフェースを介してシステムのエントロピーソースを読み取り、Cloudflare Workers などの Wasm-GC ホスト環境ではフックを介してホストのランダムソースを注入できます。

## 使用例

`moon.pkg` でインポートします：

```moonbit
import {
  "anydb/api/crypto",
}
```

メッセージダイジェストの計算、鍵派生、および定時比較の実行：

```moonbit
// SHA-256 と HMAC-SHA256 のダイジェストを計算
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 のルールに従って PBKDF2 鍵派生を実行
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// 定時比較を使用してタイミングサイドチャネルを回避
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

OS のランダムデバイスがない環境（Cloudflare Workers など）では、起動時にホストのランダムソースを登録します：

```moonbit
// ホストが提供する暗号レベルのランダムバイト生成器を注入
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## インターフェース説明

### ダイジェストと認証アルゴリズム

- `sha256(data)` / `sha256_hex(data)`：SHA-256 の生バイトまたは16進文字列を計算
- `sha1(data)` / `sha1_hex(data)`：SHA-1 の生バイトまたは16進文字列を計算（スクリプトのダイジェスト検証やハンドシェイク計算など）
- `hmac_sha256(key, msg)`：HMAC-SHA256 メッセージ認証コードを計算
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：PBKDF2-HMAC-SHA256 派生鍵を計算
- `md5(data)` / `md5_hex(data)`：MD5 ダイジェストを計算。PostgreSQL の従来の MD5 認証で使用
- `constant_time_eq(a, b)`：固定長のバイトスライスを定時で比較

### エンコードと安全なランダム生成

- `hex_encode(data)` / `hex_decode(str)`：小文字16進エンコードと、厳密に偶数長の ASCII 16進デコード。形式が不正な場合は `CryptoError` をスロー
- `base64_encode(data)` / `base64_decode(str)`：標準 Base64 のエンコードとデコード。形式が誤っている場合は `CryptoError` をスロー
- `base64url_encode(data)` / `base64url_decode(str)`：パディングなしの URL セーフ Base64（RFC 4648）のエンコードとデコード。末尾ビットを検証し、不正な入力時には `CryptoError` をスロー
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：安全なランダムバイトの取得、カスタムランダムソースフックの登録、および現在の環境で利用可能な CSPRNG の有無を検出

ソースコードとユニットテストは [crypto](https://github.com/anydb-run/api/tree/main/crypto) を参照してください。
