# crypto

Isang extension library para sa mga cryptographic primitive at random bytes na purong ipinatupad sa MoonBit, na sumusuporta sa mga target na Native at Wasm-GC nang hindi nangangailangan ng built-in na cryptographic bindings ng runtime.

Sakop nito ang SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5, at constant-time comparison, na tumutugon sa mga pangangailangan ng PostgreSQL SCRAM-SHA-256 / MD5 authentication at digest encoding; para sa random bytes, binabasa ng Native side ang system entropy source sa pamamagitan ng platform cryptographic interface, habang sa mga Wasm-GC host environment tulad ng Cloudflare Workers, maaaring i-inject ang host random source sa pamamagitan ng hook.

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Kalkulahin ang message digest, i-derive ang key, at magsagawa ng constant-time verification:

```moonbit
// Kalkulahin ang SHA-256 at HMAC-SHA256 digest
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Isagawa ang PBKDF2 key derivation ayon sa mga tuntunin ng SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Gamitin ang constant-time comparison para maiwasan ang timing side channel
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Sa mga environment na walang OS random device (tulad ng Cloudflare Workers), i-register ang host random source sa pagsisimula:

```moonbit
// I-inject ang host-provided na cryptographic-grade random byte generator
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Mga paliwanag sa interface

### Mga algorithm para sa digest at authentication

- `sha256(data)` / `sha256_hex(data)`: Kinakalkula ang SHA-256 raw bytes o hexadecimal string
- `sha1(data)` / `sha1_hex(data)`: Kinakalkula ang SHA-1 raw bytes o hexadecimal string (tulad ng para sa script digest verification at handshake computation)
- `hmac_sha256(key, msg)`: Kinakalkula ang HMAC-SHA256 message authentication code
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Kinakalkula ang PBKDF2-HMAC-SHA256 derived key
- `md5(data)` / `md5_hex(data)`: Kinakalkula ang MD5 digest, para sa tradisyonal na MD5 authentication ng PostgreSQL
- `constant_time_eq(a, b)`: Constant-time comparison para sa fixed-length byte slices

### Encoding at secure random

- `hex_encode(data)` / `hex_decode(str)`: Lowercase hexadecimal encoding at strict even-length ASCII hexadecimal decoding; maglalabas ng `CryptoError` kung ilegal ang format
- `base64_encode(data)` / `base64_decode(str)`: Standard Base64 encoding at decoding; maglalabas ng `CryptoError` kung may error sa format
- `base64url_encode(data)` / `base64url_decode(str)`: No-padding, URL-safe Base64 (RFC 4648) encoding at decoding; i-verify ang trailing bits at maglabas ng `CryptoError` kung ilegal ang input
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Kumuha ng secure random bytes, mag-register ng custom random source hook, at suriin kung mayroong available na CSPRNG sa kasalukuyang environment

Ang source code at unit tests ay makikita sa [crypto](https://github.com/anydb-run/api/tree/main/crypto).
