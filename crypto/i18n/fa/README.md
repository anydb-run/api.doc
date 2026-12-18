# crypto

کتابخانه‌ای برای عملیات رمزنگاری و تولید بایت‌های تصادفی که کاملاً با MoonBit پیاده‌سازی شده و هم‌زمان اهداف Native و Wasm-GC را پشتیبانی می‌کند؛ بدون وابستگی به رابط‌های رمزنگاری داخلی زمان اجرا.

پوشش SHA-256، SHA-1، HMAC-SHA256، PBKDF2-HMAC-SHA256، MD5 و مقایسهٔ زمان‌ثابت؛ برآورده‌سازی نیازهای احراز هویت PostgreSQL SCRAM-SHA-256 / MD5 و کدگذاری خلاصه‌ها؛ در سمت Native بایت‌های تصادفی از طریق رابط‌های رمزنگاری پلتفرم و با خواندن منبع آنتروپی سیستم به دست می‌آیند، در محیط‌های میزبان Wasm-GC مانند Cloudflare Workers می‌توان منبع تصادفی میزبان را از طریق هک تزریق کرد.

## مثال استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/crypto",
}
```

محاسبهٔ خلاصهٔ پیام، اشتقاق کلید و انجام مقایسهٔ زمان‌ثابت:

```moonbit
// محاسبهٔ خلاصه‌های SHA-256 و HMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// اجرای اشتقاق کلید PBKDF2 مطابق قواعد SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// استفاده از مقایسهٔ زمان‌ثابت برای جلوگیری از کانال جانبی زمانی
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

در محیط‌هایی بدون دستگاه تصادفی سیستم‌عامل (مانند Cloudflare Workers)، هنگام راه‌اندازی منبع تصادفی میزبان را ثبت کنید:

```moonbit
// تزریق مولد بایت‌های تصادفی سطح رمزنگاری ارائه‌شده توسط میزبان
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## توضیح رابط

### الگوریتم‌های خلاصه و احراز هویت

- `sha256(data)` / `sha256_hex(data)`: محاسبهٔ بایت‌های خام یا رشتهٔ شانزدهی SHA-256
- `sha1(data)` / `sha1_hex(data)`: محاسبهٔ بایت‌های خام یا رشتهٔ شانزدهی SHA-1 (مانند بررسی خلاصهٔ اسکریپت و محاسبات دست‌دادن)
- `hmac_sha256(key, msg)`: محاسبهٔ کد تأیید پیام HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: محاسبهٔ کلید مشتق‌شدهٔ PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: محاسبهٔ خلاصهٔ MD5 برای استفاده در احراز هویت سنتی MD5 در PostgreSQL
- `constant_time_eq(a, b)`: مقایسهٔ زمان‌ثابت برش‌های بایتی با طول ثابت

### کدگذاری و اعداد تصادفی امن

- `hex_encode(data)` / `hex_decode(str)`: کدگذاری شانزدهی با حروف کوچک و رمزگشایی دقیق رشتهٔ شانزدهی ASCII با طول زوج؛ در صورت نامعتبر بودن فرمت، `CryptoError` پرتاب می‌کند
- `base64_encode(data)` / `base64_decode(str)`: کدگذاری و رمزگشایی Base64 استاندارد؛ در صورت خطای فرمت، `CryptoError` پرتاب می‌کند
- `base64url_encode(data)` / `base64url_decode(str)`: کدگذاری و رمزگشایی Base64 امن برای URL بدون پرکننده (RFC 4648)؛ بررسی بیت‌های انتهایی و پرتاب `CryptoError` در ورودی نامعتبر
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: دریافت بایت‌های تصادفی امن، ثبت هک منبع تصادفی سفارشی و بررسی وجود CSPRNG قابل‌استفاده در محیط فعلی

کد منبع و آزمون‌های واحد را در [crypto](https://github.com/anydb-run/api/tree/main/crypto) ببینید.
