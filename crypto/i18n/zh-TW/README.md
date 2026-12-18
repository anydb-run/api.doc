# crypto

純 MoonBit 實作的加密原語與隨機位元組擴充套件，同時支援 Native 與 Wasm-GC 目標，無需依賴執行階段內建的密碼學綁定。

涵蓋 SHA-256、SHA-1、HMAC-SHA256、PBKDF2-HMAC-SHA256、MD5 與恆定時間比對，符合 PostgreSQL SCRAM-SHA-256 / MD5 驗證以及摘要編碼需求；隨機位元組在 Native 端透過平台密碼學介面讀取系統熵源，在 Cloudflare Workers 等 Wasm-GC 主機環境則可透過掛鉤注入主機的隨機來源。

## 使用範例

在 `moon.pkg` 中引入：

```moonbit
import {
  "anydb/api/crypto",
}
```

計算訊息摘要、進行金鑰派生並執行恆定時間校驗：

```moonbit
// 計算 SHA-256 與 HMAC-SHA256 摘要
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// 依照 SCRAM-SHA-256 規則執行 PBKDF2 金鑰派生
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// 使用恆定時間比對避免時間側通道
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

在無作業系統隨機裝置的環境中（例如 Cloudflare Workers），於啟動時註冊主機的隨機來源：

```moonbit
// 注入主機提供的加密級隨機位元組產生器
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## 介面說明

### 摘要與驗證演算法

- `sha256(data)` / `sha256_hex(data)`：計算 SHA-256 原始位元組或十六進位字串
- `sha1(data)` / `sha1_hex(data)`：計算 SHA-1 原始位元組或十六進位字串（例如指令碼摘要校驗與握手計算）
- `hmac_sha256(key, msg)`：計算 HMAC-SHA256 訊息驗證碼
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：計算 PBKDF2-HMAC-SHA256 派生金鑰
- `md5(data)` / `md5_hex(data)`：計算 MD5 摘要，供 PostgreSQL 傳統 MD5 驗證使用
- `constant_time_eq(a, b)`：定長位元組切片恆定時間比對

### 編碼與安全隨機

- `hex_encode(data)` / `hex_decode(str)`：小寫十六進位編碼與嚴格偶數長度 ASCII 十六進位解碼，格式不合法時拋出 `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`：標準 Base64 編解碼，格式錯誤時拋出 `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`：無填充 URL 安全 Base64（RFC 4648）編解碼，驗證尾端位元並在輸入不合法時拋出 `CryptoError`
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：取得安全隨機位元組、註冊自訂隨機來源掛鉤，以及偵測目前環境是否具備可用的 CSPRNG

原始碼與單元測試請見 [crypto](https://github.com/anydb-run/api/tree/main/crypto)。
