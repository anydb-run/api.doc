# hix/cookie

میان‌افزار صدور، به‌روزسازی خودکار و استخراج ناهم‌زمان هویت کاربر برای کوکی دستگاه بی‌حالت (نام پیش‌فرض `i`)

هر شناسه دستگاه از ۱۶ بایت عدد تصادفی رمزنگاری و ۳ بایت روزهای صدور به رشتهٔ ۲۶ نویسه‌ای base64url کدگذاری می‌شود؛ در نخستین بازدید، کوکی بلندمدت `HttpOnly` به‌طور خودکار صادر می‌گردد، پس از رسیدن به فاصلهٔ به‌روزسازی، تمدید متغیری انجام می‌شود و هم‌زمان بارگذاری تنبل شناسهٔ نشست کاربر بر حسب نیاز نیز پشتیبانی می‌گردد.

در صورت نیاز به استخراج خودکار دامنهٔ قابل ثبت eTLD+1 بر اساس فهرست پسوند عمومی (PSL) برای اشتراک‌گذاری کوکی میان زیردامنه‌ها، از [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) استفاده کنید.

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

میان‌افزار را پیکره‌سازی کرده و هویت دستگاه و کاربر را در توابع پردازش RPC استخراج کنید:

```moonbit
// ساخت میان‌افزار با کل‌بک جستجوی هویت کاربر
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // برگشت 0UL یعنی مهمان، غیرصفر یعنی شناسهٔ کاربر واردشده
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// استخراج بر حسب نیاز در تابع پردازش RPC (نتایج درون هر دسته به‌طور خودکار کش می‌شوند)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## توضیح رابط

### میان‌افزار و استراتژی دامنه

- `CookieI()`: ساخت میان‌افزار کوکی دستگاه پیش‌فرض (نام `"i"`، تنها دامنهٔ جاری، به‌روزسازی پیش‌فرض ۱۲ روزه)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ساخت و اتصال کل‌بک ناهم‌زمان تحلیل هویت کاربر؛ گزینهٔ دوم به‌طور اضافی `@srv.Request` را دریافت می‌کند
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: پیکره‌سازی نام کوکی، استراتژی دامنه، ویژگی `Secure` و مشخص کردن اعتماد به `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: تنظیم فاصلهٔ به‌روزسازی و منبع ساعت
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: تعیین یا جایگزینی آنالایزر ناهم‌زمان هویت کاربر برای نمونهٔ موجود
- `CookieI::wrap(next)`: پیاده‌سازی `@srv.Layer`، تزریق شناسهٔ دستگاه و کل‌بک جستجو در ویژگی‌های درخواست و نوشتن `Set-Cookie` بر حسب نیاز
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: تعریف استراتژی `Domain` به‌صورت Host-Only، دامنهٔ ثابت، یا تحلیل سفارشی

### استخراج هویت و انواع داده

- `extract_device(ctx)`: استخراج `DeviceId` دستهٔ فعلی؛ در صورت عدم اتصال میان‌افزار، شناسهٔ جدیدی به‌طور موقت تولید می‌شود
- `extract_guest_uid(ctx)`: فراخوانی کل‌بک جستجوی پیکره‌شده برای استخراج `GuestUid` (غیروارد = `0`)، اشتراک کش درون‌دسته‌ای با `extract_uid`
- `extract_uid(ctx)`: استخراج `Uid` کاربر واردشده؛ در صورت برگشت `0` از جستجو، خطای وضعیت `NeedSignin` صادر می‌شود
- `DeviceId`: ارائهٔ `to_bytes()`، `to_base64()` (کلید مسیری ۲۲ نویسه‌ای)، `is_new()` و `is_renewed()`
- `Uid` / `GuestUid`: انواع بسته‌بندی هویت کاربر؛ شناسهٔ `UInt64` را از طریق `val()` دریافت می‌کنید
- `CookieError`: خطای اعتبارسنجی پیکره‌سازی، شامل `BadDomain`، `BadName` و `message()`

### کدگذاری و توابع کمکی ثابت

- `b64url_encode(data)` / `b64url_decode(str)`: کدگذاری/کدگشایی base64url بدون پدینگ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: توابع کمکی نرمال‌سازی و اعتبارسنجی نحوی دامنه
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: ثابت‌های نام پیش‌فرض کوکی، ثانیهٔ به‌روزسازی پیش‌فرض، طول بایت شناسهٔ دستگاه و حد بالای دورهٔ اعتبار
