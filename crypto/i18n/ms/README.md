# crypto

Pustaka pengembangan primitif kriptografi dan bait rawak yang dilaksanakan sepenuhnya dalam MoonBit, menyokong sasaran Native dan Wasm-GC tanpa memerlukan kebergantungan pada ikatan kriptografi terbina dalam masa jalan.

Merangkumi SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5 dan perbandingan masa malar, memenuhi keperluan pengesahan PostgreSQL SCRAM-SHA-256 / MD5 serta pengekodan ringkasan; bait rawak di hujung Native membaca sumber entropi sistem melalui antara muka kriptografi platform, manakala dalam persekitaran hos Wasm-GC seperti Cloudflare Workers, sumber rawak hos boleh disuntik melalui cangkuk.

## Contoh penggunaan

Masukkan dalam `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Kira ringkasan mesej, terbitkan kunci dan lakukan pengesahan masa malar:

```moonbit
// Kira ringkasan SHA-256 dan HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Laksanakan penerbitan kunci PBKDF2 mengikut peraturan SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Gunakan perbandingan masa malar untuk mengelakkan saluran sisi pemasaan
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Dalam persekitaran tanpa peranti rawak sistem operasi (seperti Cloudflare Workers), daftar sumber rawak hos semasa permulaan:

```moonbit
// Suntik penjana bait rawak peringkat kriptografi yang disediakan oleh hos
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Penerangan antara muka

### Algoritma ringkasan dan pengesahan

- `sha256(data)` / `sha256_hex(data)`: Kira bait mentah atau rentetan heksadesimal SHA-256
- `sha1(data)` / `sha1_hex(data)`: Kira bait mentah atau rentetan heksadesimal SHA-1 (seperti pengesahan ringkasan skrip dan pengiraan jabat tangan)
- `hmac_sha256(key, msg)`: Kira kod pengesahan mesej HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: Kira kunci terbitan PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: Kira ringkasan MD5 untuk kegunaan pengesahan MD5 tradisional PostgreSQL
- `constant_time_eq(a, b)`: Perbandingan hirisan bait berpanjang tetap pada masa malar

### Pengekodan dan rawak selamat

- `hex_encode(data)` / `hex_decode(str)`: Pengekodan heksadesimal huruf kecil dan penyahkodan heksadesimal ASCII berpanjang genap yang ketat; lontarkan `CryptoError` jika format tidak sah
- `base64_encode(data)` / `base64_decode(str)`: Pengekodan dan penyahkodan Base64 standard; lontarkan `CryptoError` jika format salah
- `base64url_encode(data)` / `base64url_decode(str)`: Pengekodan dan penyahkodan Base64 selamat URL tanpa padding (RFC 4648); sahkan bit hujung dan lontarkan `CryptoError` jika input tidak sah
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: Dapatkan bait rawak selamat, daftar cangkuk sumber rawak tersuai, dan semak sama ada persekitaran semasa mempunyai CSPRNG yang tersedia

Kod sumber dan ujian unit boleh didapati di [crypto](https://github.com/anydb-run/api/tree/main/crypto).
