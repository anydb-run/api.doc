# hix/cookie

بے حالت ڈیوائس کوکی (ڈیفالٹ نام `i`) جاری کرنے، خودکار تجدید اور غیر متزامن صارف شناخت اخذ کرنے والے مڈل ویئر۔

ہر ڈیوائس شناخت 16 بائٹس کی کریپٹوگرافک رینڈم نمبر اور 3 بائٹس کے جاری ہونے کے دنوں سے مشتمل 26 حروف پر مشتمل base64url اسٹرنگ میں کوڈ کی جاتی ہے؛ پہلی رسائی پر خودکار طور پر `HttpOnly` طویل مدتی کوکی جاری کی جاتی ہے، تجدید کے مقررہ وقفے پر خودکار طور پر اسکرولنگ تجدید ہوتی ہے، اور ساتھ ہی طلب پر صارف سیشن ID کو لیزی لوڈ بھی کیا جا سکتا ہے۔

اگر عوامی سافکس لسٹ کی بنیاد پر قابل رجسٹریشن ڈومین eTLD+1 خودکار طور پر اخذ کرکے ذیلی ڈومینز میں کوکی شیئر کرنی ہو، تو [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) کے ساتھ استعمال کریں۔

## استعمال کا نمونہ

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

مڈل ویئر کو کنفیگر کریں اور RPC ہینڈلنگ فنکشن میں ڈیوائس اور صارف کی شناخت اخذ کریں:

```moonbit
// صارف شناخت کی کوالی کال بیک کے ساتھ مڈل ویئر بنائیں
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL واپس کرنا مہمان کو ظاہر کرتا ہے، غیر صفر قدر لاگ اِن صارف کی ID ظاہر کرتی ہے
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC ہینڈلنگ فنکشن میں حسبِ ضرورت اخذ کریں (ایک ہی بیچ میں نتائج خودکار طور پر کیش ہو جاتے ہیں)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## انٹرفیس کی وضاحت

### مڈل ویئر اور ڈومین حکمتِ عملی

- `CookieI()`: ڈیفالٹ ڈیوائس کوکی مڈل ویئر بناتا ہے (نام `"i"`، صرف موجودہ ڈومین، ڈیفالٹ 12 دن کی تجدید)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: غیر متزامن صارف شناخت کی کوالی کال بیک بناتا اور منسلق کرتا ہے؛ دوسرے میں اضافی طور پر `@srv.Request` بھی وصول کیا جاتا ہے
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: کوکی کا نام، ڈومین حکمتِ عملی، `Secure` خصوصیت اور `X-Forwarded-Host` پر اعتماد کے اختیار کو کنفیگر کرتا ہے
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: تجدید کا وقفہ اور گھڑی کا ماخذ مقرر کرتا ہے
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: موجودہ انسٹانس کے لیے غیر متزامن صارف شناخت کی کوالی کو مقرر یا تبدیل کرتا ہے
- `CookieI::wrap(next)`: `@srv.Layer` کو نافذ کرتا ہے، ڈیوائس شناخت اور کوالی کال بیک کو درخواست کی خصوصیات میں شامل کرتا ہے اور حسبِ ضرورت `Set-Cookie` لکھتا ہے
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only، مقررہ ڈومین یا حسبِ ضرورت تحلیل کی `Domain` حکمتِ عملی متعین کرتا ہے

### شناخت اخذ اور ڈیٹا اقسام

- `extract_device(ctx)`: موجودہ بیچ کی `DeviceId` اخذ کرتا ہے؛ اگر مڈل ویئر منسلق نہ ہو تو عارضی طور پر نئی شناخت بناتا ہے
- `extract_guest_uid(ctx)`: کنفیگر کردہ کوالی کال بیک کو بلا کر `GuestUid` اخذ کرتا ہے (لاگ اِن نہ ہونے پر `0`)، اور `extract_uid` کے ساتھ بیچ اند
- `extract_uid(ctx)`：لاگ اِن صارف کے `Uid` کو اخذ کرتا ہے؛ اگر کویری `0` لوٹائے تو `NeedSignin` اسٹیٹ ایرر پھینکتا ہے
- `DeviceId`：`to_bytes()`، `to_base64()` (22 حروف کی روٹنگ کلیدی)، `is_new()` اور `is_renewed()` فراہم کرتا ہے
- `Uid` / `GuestUid`：صارف کی شناخت کی پیکیجنگ قسم، جس سے `val()` کے ذریعے `UInt64` شناخت حاصل کی جاتی ہے
- `CookieError`：ترتیبات کی جانچ کا ایرر، جس میں `BadDomain`، `BadName` اور `message()` شامل ہیں

### انکوڈنگ اور مستقلات کی معاون افعال

- `b64url_encode(data)` / `b64url_decode(str)`：بغیر پلنگ والے base64url انکوڈ/ڈیکوڈ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：ڈومین کی معیاری شکل اور نحوی جانچ کے معاون افعال
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie کا ڈیفالٹ نام، ڈیفالٹ تجدید سیکنڈز، ڈیوائس شناخت کے بائٹس اور زیادہ سے زیادہ مدت کے مستقلات
