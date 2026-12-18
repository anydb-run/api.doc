# crypto

ਸਿਰਫ਼ MoonBit ਵਿੱਚ ਲਾਗੂ ਕੀਤੀ ਗਈ ਐਨਕ੍ਰਿਪਸ਼ਨ ਪ੍ਰਿਮਿਟਿਵ ਅਤੇ ਰੈਂਡਮ ਬਾਈਟ ਐਕਸਪੈਨਸ਼ਨ ਲਾਇਬ੍ਰੇਰੀ, ਜੋ Native ਅਤੇ Wasm-GC ਦੋਵਾਂ ਟਾਰਗੇਟਾਂ ਨੂੰ ਸਪੋਰਟ ਕਰਦੀ ਹੈ ਅਤੇ ਰਨਟਾਈਮ ਦੇ ਅੰਦਰੂਨੀ ਕ੍ਰਿਪਟੋਗ੍ਰਾਫੀ ਬਾਈਂਡਿੰਗਾਂ ਉੱਤੇ ਨਿਰਭਰ ਨਹੀਂ ਕਰਦੀ।

ਇਹ SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 ਅਤੇ ਸਥਿਰ-ਸਮੇਂ ਵਾਲੀ ਤੁਲਨਾ ਨੂੰ ਕਵਰ ਕਰਦੀ ਹੈ, ਜੋ PostgreSQL SCRAM-SHA-256 / MD5 ਪ੍ਰਮਾਣੀਕਰਨ ਅਤੇ ਡਾਇਜੈਸਟ ਐਨਕੋਡਿੰਗ ਦੀਆਂ ਲੋੜਾਂ ਪੂਰੀਆਂ ਕਰਦੀ ਹੈ; Native ਪੱਖ ਉੱਤੇ ਰੈਂਡਮ ਬਾਈਟ ਪਲੇਟਫਾਰਮ ਦੇ ਕ੍ਰਿਪਟੋਗ੍ਰਾਫੀ ਇੰਟਰਫੇਸ ਰਾਹੀਂ ਸਿਸਟਮ ਦੇ ਐਂਟਰੋਪੀ ਸਰੋਤ ਤੋਂ ਪੜ੍ਹੇ ਜਾਂਦੇ ਹਨ, ਜਦਕਿ Cloudflare Workers ਵਰਗੇ Wasm-GC ਹੋਸਟ ਵਾਤਾਵਰਣਾਂ ਵਿੱਚ ਹੋਸਟ ਦੇ ਰੈਂਡਮ ਸਰੋਤ ਨੂੰ ਹੁੱਕ ਰਾਹੀਂ ਇੰਜੈਕਟ ਕੀਤਾ ਜਾ ਸਕਦਾ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇਸ ਨੂੰ ਇੰਟਰੋਡਿਊਸ ਕਰੋ:

```moonbit
import {
  "anydb/api/crypto",
}
```

ਸੁਨੇਹੇ ਦਾ ਡਾਇਜੈਸਟ ਕੈਲਕੁਲੇਟ ਕਰੋ, ਕੁੰਜੀ ਨਿਸ਼ਪਾਦਿਤ ਕਰੋ ਅਤੇ ਸਥਿਰ-ਸਮੇਂ ਵਾਲੀ ਜਾਂਚ ਕਰੋ:

```moonbit
// SHA-256 ਅਤੇ HMAC-SHA256 ਡਾਇਜੈਸਟ ਕੈਲਕੁਲੇਟ ਕਰੋ
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 ਨਿਯਮਾਂ ਅਨੁਸਾਰ PBKDF2 ਕੁੰਜੀ ਨਿਸ਼ਪਾਦਨ ਕਰੋ
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// ਸਮੇਂ-ਆਧਾਰਿਤ ਸਾਈਡ-ਚੈਨਲ ਹਮਲਿਆਂ ਤੋਂ ਬਚਣ ਲਈ ਸਥਿਰ-ਸਮੇਂ ਵਾਲੀ ਤੁਲਨਾ ਵਰਤੋ
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ਬਿਨਾਂ ਓਪਰੇਟਿੰਗ ਸਿਸਟਮ ਦੇ ਰੈਂਡਮ ਡਿਵਾਈਸ ਵਾਲੇ ਵਾਤਾਵਰਣਾਂ ਵਿੱਚ (ਜਿਵੇਂ Cloudflare Workers), ਸ਼ੁਰੂਆਤ ਵੇਲੇ ਹੋਸਟ ਦਾ ਰੈਂਡਮ ਸਰੋਤ ਰਜਿਸਟਰ ਕਰੋ:

```moonbit
// ਹੋਸਟ ਵੱਲੋਂ ਪ੍ਰਦਾਨ ਕੀਤੇ ਕ੍ਰਿਪਟੋਗ੍ਰਾਫਿਕ-ਗ੍ਰੇਡ ਰੈਂਡਮ ਬਾਈਟ ਜਨਰੇਟਰ ਨੂੰ ਇੰਜੈਕਟ ਕਰੋ
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

### ਡਾਇਜੈਸਟ ਅਤੇ ਪ੍ਰਮਾਣੀਕਰਨ ਐਲਗੋਰਿਦਮ

- `sha256(data)` / `sha256_hex(data)`：SHA-256 ਦੇ ਮੂਲ ਬਾਈਟ ਜਾਂ ਹੈਕਸਾਡੈਸਿਮਲ ਸਟਰਿੰਗ ਦੀ ਗਣਨਾ ਕਰੋ
- `sha1(data)` / `sha1_hex(data)`：SHA-1 ਦੇ ਮੂਲ ਬਾਈਟ ਜਾਂ ਹੈਕਸਾਡੈਸਿਮਲ ਸਟਰਿੰਗ ਦੀ ਗਣਨਾ ਕਰੋ (ਜਿਵੇਂ ਸਕ੍ਰਿਪਟ ਡਾਇਜੈਸਟ ਜਾਂਚ ਅਤੇ ਹੈਂਡਸ਼ੇਕ ਗਣਨਾ ਲਈ)
- `hmac_sha256(key, msg)`：HMAC-SHA256 ਮੈਸੇਜ ਆਥੈਂਟੀਕੇਸ਼ਨ ਕੋਡ ਦੀ ਗਣਨਾ ਕਰੋ
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`：PBKDF2-HMAC-SHA256 ਨਿਸ਼ਪਾਦਿਤ ਕੁੰਜੀ ਦੀ ਗਣਨਾ ਕਰੋ
- `md5(data)` / `md5_hex(data)`：MD5 ਡਾਇਜੈਸਟ ਦੀ ਗਣਨਾ ਕਰੋ, ਜੋ PostgreSQL ਦੇ ਰਵਾਇਤੀ MD5 ਪ੍ਰਮਾਣੀਕਰਨ ਲਈ ਵਰਤਿਆ ਜਾਂਦਾ ਹੈ
- `constant_time_eq(a, b)`：ਸਥਿਰ-ਲੰਬਾਈ ਵਾਲੇ ਬਾਈਟ ਸਲਾਈਸਾਂ ਦੀ ਸਥਿਰ-ਸਮੇਂ ਵਾਲੀ ਤੁਲਨਾ ਕਰੋ

### ਐਨਕੋਡਿੰਗ ਅਤੇ ਸੁਰੱਖਿਅਤ ਰੈਂਡਮਨੈੱਸ

- `hex_encode(data)` / `hex_decode(str)`：ਛੋਟੇ ਅੱਖਰਾਂ ਵਾਲੀ ਹੈਕਸਾਡੈਸਿਮਲ ਐਨਕੋਡਿੰਗ ਅਤੇ ਸਖ਼ਤ ਜੋੜੀ-ਲੰਬਾਈ ਵਾਲੀ ASCII ਹੈਕਸਾਡੈਸਿਮਲ ਡੀਕੋਡਿੰਗ; ਅਮਾਨ ਫਾਰਮੈਟ ਹੋਣ `CryptoError` ਥ੍ਰੋ ਕਰੋ
- `base64_encode(data)` / `base64_decode(str)`：ਮਿਆਰੀ Base64 ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ; ਫਾਰਮੈਟ ਗਲਤ ਹੋਣ `CryptoError` ਥ੍ਰੋ ਕਰੋ
- `base64url_encode(data)` / `base64url_decode(str)`：ਬਿਨਾਂ ਪੈਡਿੰਗ ਵਾਲੀ URL-ਸੁਰੱਖਿਅਤ Base64 (RFC 4648) ਐਨਕੋਡਿੰਗ ਅਤੇ ਡੀਕੋਡਿੰਗ; ਆਖ਼ਰੀ ਬਿੱਟਾਂ ਦੀ ਜਾਂਚ ਕਰੋ ਅਤੇ ਅਮਾਨ ਇਨਪੁੱਟ ਹੋਣ `CryptoError` ਥ੍ਰੋ ਕਰੋ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`：ਸੁਰੱਖਿਅਤ ਰੈਂਡਮ ਬਾਈਟ ਪ੍ਰਾਪਤ ਕਰੋ, ਕਸਟਮ ਰੈਂਡਮ ਸਰੋਤ ਹੁੱਕ ਰਜਿਸਟਰ ਕਰੋ ਅਤੇ ਜਾਂਚੋ ਕਿ ਮੌਜੂਦਾ ਵਾਤਾਵਰਣ ਵਿੱਚ ਉਪਲਬਧ CSPRNG ਹੈ ਜਾਂ ਨਹੀਂ

ਸੋਰਸ ਕੋਡ ਅਤੇ ਯੂਨਿਟ ਟੈਸਟ [crypto](https://github.com/anydb-run/api/tree/main/crypto) ਵਿੱਚ ਦੇਖੋ।
