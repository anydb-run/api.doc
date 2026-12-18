# crypto

مكتبة مُنفَّذة بالكامل بلغة MoonBit لتوفير بدائيات التشفير وتوسيع البايتات العشوائية، وتدعم في الوقت نفسه أهداف Native وWasm-GC دون الحاجة إلى الاعتماد على روابط التشفير المدمجة في وقت التشغيل.

تغطي SHA-256 وSHA-1 وHMAC-SHA256 وPBKDF2-HMAC-SHA256 وMD5 والمقارنة ذات الزمن الثابت، بما يلبي متطلبات مصادقة PostgreSQL عبر SCRAM-SHA-256 / MD5 واحتياجات ترميز الملخصات؛ أما البايتات العشوائية فتُستخرج في جانب Native من مصدر الإنتروبيا في النظام عبر واجهات التشفير الخاصة بالمنصة، بينما يمكن في بيئات استضافة Wasm-GC مثل Cloudflare Workers حقن مصدر عشوائية من المضيف عبر خطافات.

## أمثلة على الاستخدام

أضفها في `moon.pkg`:

```moonbit
import {
  "anydb/api/crypto",
}
```

احسب ملخص الرسالة واشتق المفتاح وأجرِ مقارنة ذات زمن ثابت:

```moonbit
// حساب ملخصي SHA-256 وHMAC-SHA256
let digest = @crypto.sha256_hex(b"hello")
let mac = @crypto.hmac_sha256(b"secret-key", b"message")

// تنفيذ اشتقاق المفتاح باستخدام PBKDF2 وفق قواعد SCRAM-SHA-256
let derived = @crypto.pbkdf2_hmac_sha256(b"password", b"salt", 4096)

// استخدام المقارنة ذات الزمن الثابت لتجنب قنوات الهجوم القائمة على التوقيت
let verified = @crypto.constant_time_eq(mac, mac)
let _ = (digest, derived, verified)
```

في البيئات التي لا تتوفر فيها أجهزة عشوائية تابعة لنظام التشغيل (مثل Cloudflare Workers)، سجّل مصدر العشوائية الخاص بالمضيف عند بدء التشغيل:

```moonbit
// حقن مولّد بايتات عشوائية بمستوى التشفير يقدّمه المضيف
@crypto.set_random_hook(len => host_random_bytes(len))
if @crypto.has_csprng() {
  let nonce = @crypto.random_bytes(18)
  let _ = nonce
}
```

## توضيح الواجهات

### خوارزميات الملخص والمصادقة

- `sha256(data)` / `sha256_hex(data)`: حساب SHA-256 للبايتات الخام أو لسلسلة نصية بنظام الست عشري
- `sha1(data)` / `sha1_hex(data)`: حساب SHA-1 للبايتات الخام أو لسلسلة نصية بنظام الست عشري (مثل التحقق من ملخصات البرامج النصية وحسابات المصافحة)
- `hmac_sha256(key, msg)`: حساب رمز مصادقة الرسالة HMAC-SHA256
- `pbkdf2_hmac_sha256(password, salt, iterations, dk_len?)`: حساب المفتاح المشتق باستخدام PBKDF2-HMAC-SHA256
- `md5(data)` / `md5_hex(data)`: حساب ملخص MD5 لاستخدامه في مصادقة PostgreSQL التقليدية بنظام MD5
- `constant_time_eq(a, b)`: مقارنة شرائح بايتات ثابتة الطول باستخدام مقارنة ذات زمن ثابت

### الترميز والعشوائية الآمنة

- `hex_encode(data)` / `hex_decode(str)`: ترميز بنظام الست عشري بأحرف صغيرة وفك ترميز سلاسل ASCII سداسية عشرية ذات طول زوجي صارم؛ ويُطلَق `CryptoError` عند وجود تنسيق غير صالح
- `base64_encode(data)` / `base64_decode(str)`: ترميز وفك ترميز Base64 القياسي؛ ويُطلَق `CryptoError` عند وجود خطأ في التنسيق
- `base64url_encode(data)` / `base64url_decode(str)`: ترميز وفك ترميز Base64 الآمن للروابط (RFC 4648) من دون حشو؛ مع التحقق من البتات النهائية وإطلاق `CryptoError` عند وجود إدخال غير صالح
- `random_bytes(len)` / `set_random_hook(fn)` / `has_csprng()`: الحصول على بايتات عشوائية آمنة، وتسجيل خطاف لمصدر عشوائية مخصص، والتحقق مما إذا كانت البيئة الحالية توفر CSPRNG متاحًا

يُرجى الرجوع إلى [crypto](https://github.com/anydb-run/api/tree/main/crypto) للاطلاع على الكود المصدري واختبارات الوحدة.
