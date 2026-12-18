# crypto

Pure MoonBit implementation of cryptographic primitives and random byte extension libraries, supporting both Native and Wasm-GC targets without relying on runtime built-in cryptography bindings.

Covers SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5, and constant-time comparison, satisfying PostgreSQL SCRAM-SHA-256 / MD5 authentication and digest encoding requirements; random bytes are read from the system entropy source via platform cryptographic interfaces on the native side, and in Wasm-GC host environments such as Cloudflare Workers, the host random source can be injected through a hook.

## Usage Examples

Import it in `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Compute message digests, derive keys, and perform constant-time verification:

```moonbit
// Compute SHA-256 and HMAC-SHA256 digests
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Perform PBKDF2 key derivation according to the SCRAM-SHA-256 specification
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Use constant-time comparison to avoid timing side channels
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

In environments without an OS random device (such as Cloudflare Workers), register the host random source at startup:

```moonbit
// Inject the host-provided cryptographically secure random byte generator
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## API Reference

### Digest and Authentication Algorithms

- `sha256(data)` / `sha256_hex(data)`: Compute the raw SHA-256 bytes or a hexadecimal string
- `sha1(data)` / `sha1_hex(data)`: Computes the raw SHA-1 bytes or a hexadecimal string (e.g., for script digest verification and handshake calculations)
- `hmac_sha256(key, msg)`: Compute an HMAC-SHA256 message authentication code
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Computes a derived key using PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Compute an MD5 digest for use with PostgreSQL's legacy MD5 authentication
- `constant_time_eq(a, b)`: Constant-time comparison of fixed-length byte slices

### Encoding and Secure Randomness

- `hex_encode(data)` / `hex_decode(str)`: Lowercase hexadecimal encoding and strict even-length ASCII hexadecimal decoding; throws `CryptoError` on invalid format
- `base64_encode(data)` / `base64_decode(str)`: Standard Base64 encoding and decoding; throws `CryptoError` on malformed input
- `base64url_encode(data)` / `base64url_decode(str)`: Padding-free URL-safe Base64 (RFC 4648) encoding and decoding, validates trailing bits, and throws `CryptoError` on invalid input
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Obtains cryptographically secure random bytes, registers a custom random source hook, and checks whether the current environment has an available CSPRNG

Source code and unit tests are available at [crypto](https://github.com/anydb-run/api/tree/main/crypto).
