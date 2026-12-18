# crypto

خالص MoonBit میں تیار کردہ کریپٹو پرائمٹوز اور رینڈم بائٹس ایکسٹینشن لائبریری، جو Native اور Wasm-GC دونوں ٹارگٹس کو سپورٹ کرتی ہے، رن ٹائم کی اندرونی کریپٹوگرافی بائنڈنگز پر انحصار کی ضرورت نہیں۔

SHA-256، SHA-1، HMAC-SHA256، PBKDF2-HMAC-SHA256، MD5 اور مستقل وقت والی موازنہ کو کور کرتی ہے، PostgreSQL SCRAM-SHA-256 / MD5 تصدیق اور ڈائجسٹ انکوڈنگ کی ضروریات پوری کرتی ہے؛ Native پلیٹ فارم پر رینڈم بائٹس پلیٹ فارم کریپٹوگرافی انٹرفیس کے ذریعے سسٹم اینٹروپی سورس سے پڑھے جاتے ہیں، جبکہ Cloudflare Workers جیسے Wasm-GC ہوسٹ ماحول میں ہک کے ذریعے ہوسٹ رینڈم سورس داخل کیا جا سکتا ہے۔

## استعمال کا نمونہ

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/crypto",
}
```

میسج ڈائجسٹ کا حساب لگائیں، کلید مشتق کریں اور مستقل وقت والی جانچ کریں:

```moonbit
// SHA-256 اور HMAC-SHA256 ڈائجسٹ کا حساب لگائیں
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// SCRAM-SHA-256 کے قواعد کے مطابق PBKDF2 کلید مشتق کریں
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// وقت پر مبنی سائیڈ چینل حملوں سے بچنے کے لیے مستقل وقت والی موازنہ استعمال کریں
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

ایسے ماحول میں جہاں آپریٹنگ سسٹم کا رینڈم ڈیوائس موجود نہ ہو (مثلاً Cloudflare Workers)، شروع ہوتے ہی ہوسٹ رینڈم سورس رجسٹر کریں:

```moonbit
// ہوسٹ فراہم کردہ کریپٹوگرافک درجے کے رینڈم بائٹس جنریٹر کو داخل کریں
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## انٹرفیس کی وضاحت

### ڈائجسٹ اور تصدیقی الگورتھم

- `sha256(data)` / `sha256_hex(data)`: SHA-256 کے اصل بائٹس یا ہیکساڈیسیمل اسٹرنگ کا حساب لگائیں
- `sha1(data)` / `sha1_hex(data)`: SHA-1 کے اصل بائٹس یا ہیکساڈیسیمل اسٹرنگ کا حساب لگائیں (مثلاً اسکرپٹ ڈائجسٹ کی جانچ اور ہینڈ شیک کے حسابات کے لیے)
- `hmac_sha256(key, msg)`: HMAC-SHA256 میسج آتھنٹیکیشن کوڈ کا حساب لگائیں
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: PBKDF2-HMAC-SHA256 مشتق کلید کا حساب لگائیں
- `md5(data)` / `md5_hex(data)`: MD5 ڈائجسٹ کا حساب لگائیں، جو PostgreSQL کی روایتی MD5 تصدیق کے لیے استعمال ہوتا ہے
- `constant_time_eq(a, b)`: مستقل طول والے بائٹ اسلائسز کی مستقل وقت والی موازنہ کریں

### انکوڈنگ اور محفوظ رینڈم اعداد

- `hex_encode(data)` / `hex_decode(str)`: چھوٹے حروف والی ہیکساڈیسیمل انکوڈنگ اور سختی سے جفت طول والی ASCII ہیکساڈیسیمل ڈیکوڈنگ؛ غیر معیاری فارمیٹ پر `CryptoError` اٹھائیں
- `base64_encode(data)` / `base64_decode(str)`: معیاری Base64 انکوڈنگ اور ڈیکوڈنگ؛ غلط فارمیٹ پر `CryptoError` اٹھائیں
- `base64url_encode(data)` / `base64url_decode(str)`: بغیر پلنگ والی URL محفوظ Base64 (RFC 4648) انکوڈنگ اور ڈ
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: محفوظ بے ترتیب بائٹس حاصل کرنا، بے ترتیبی کے ماخذ کے لیے کسٹم ہُک رجسٹر کرنا، اور موجودہ ماحول میں دستی CSPRNG کی موجودگی کی جانچ

ماخذ کوڈ اور یونٹ ٹیسٹ [crypto](https://github.com/anydb-run/api/tree/main/crypto) میں دیکھیں۔
