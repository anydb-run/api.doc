# crypto

Pustaka primitif kriptografi dan ekstensi byte acak yang diimplementasikan sepenuhnya dengan MoonBit, mendukung target Native maupun Wasm-GC, tanpa bergantung pada binding kriptografi bawaan runtime.

Mencakup SHA-256, SHA-1, HMAC-SHA256, PBKDF2-HMAC-SHA256, MD5, serta perbandingan waktu-konstan, memenuhi kebutuhan autentikasi PostgreSQL SCRAM-SHA-256 / MD5 serta pengodean ringkasan; byte acak pada sisi Native dibaca dari sumber entropi sistem melalui antarmuka kriptografi platform, sedangkan pada lingkungan host Wasm-GC seperti Cloudflare Workers, sumber acak host dapat disuntikkan melalui hook.

## Contoh penggunaan

Impor di `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

Menghitung ringkasan pesan, menurunkan kunci, dan melakukan verifikasi waktu-konstan:

```moonbit
// Menghitung ringkasan SHA-256 dan HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// Melakukan penurunan kunci PBKDF2 sesuai aturan SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// Menggunakan perbandingan waktu-konstan untuk menghindari serangan side-channel berbasis waktu
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

Di lingkungan tanpa perangkat acak sistem operasi (seperti Cloudflare Workers), daftarkan sumber acak host saat startup:

```moonbit
// Menyuntikkan generator byte acak tingkat kriptografi yang disediakan host
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## Deskripsi antarmuka

### Algoritma ringkasan dan autentikasi

- `sha256(data)` / `sha256_hex(data)`: menghitung SHA-256 dalam bentuk byte mentah atau string heksadesimal
- `sha1(data)` / `sha1_hex(data)`: menghitung SHA-1 dalam bentuk byte mentah atau string heksadesimal (misalnya untuk verifikasi ringkasan skrip dan perhitungan negosiasi)
- `hmac_sha256(key, msg)`: menghitung kode autentikasi pesan HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: menghitung kunci turunan PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: menghitung ringkasan MD5 untuk digunakan dalam autentikasi MD5 tradisional PostgreSQL
- `constant_time_eq(a, b)`: membandingkan slice byte berpanjang tetap secara waktu-konstan

### Pengodean dan acak aman

- `hex_encode(data)` / `hex_decode(str)`: pengodean heksadesimal huruf kecil dan dekoding heksadesimal ASCII dengan panjang genap yang ketat; jika format tidak valid, akan melempar `CryptoError`
- `base64_encode(data)` / `base64_decode(str)`: pengodean dan dekoding Base64 standar; jika format salah, akan melempar `CryptoError`
- `base64url_encode(data)` / `base64url_decode(str)`: pengodean dan dekoding Base64 aman-URL tanpa padding (RFC 4648); memeriksa bit akhir dan melempar `CryptoError` jika input tidak valid
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: mendapatkan byte acak aman, mendaftar hook sumber acak kustom, serta memeriksa apakah lingkungan saat ini memiliki CSPRNG yang tersedia

Kode sumber dan pengujian unit dapat dilihat di [crypto](https://github.com/anydb-run/api/tree/main/crypto).
