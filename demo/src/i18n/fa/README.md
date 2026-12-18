# demo/app

بستهٔ اصلیِ ترکیبِ مسیریابی برای اپلیکیشن نمونهٔ تمام‌استکه چندهدفتی، با پشتیبانی از اجرای Native و Cloudflare Workers.

یکپارچه‌سازی خدمات RPC `/todo` و `/probe` تولیدشده توسط مولد کد، نقطهٔ پایانی بررسی سلامت `/health`، کپچای کلیک، کوکی دستگاه، محدودسازی نرخ بدنهٔ درخواست، CORS، تحلیل IP واقعی و میان‌افزارهای لاگ زنجیرهٔ ردیابی.

تعریف نمونهٔ رابط‌ها را در [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) و [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ببینید؛ کد تولیدشده را در [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) مشاهده کنید.

## نمونهٔ استفاده

وارد کردن در `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

ساختِ سرویس مسیریابی و اتصال آن به سرور HTTP میزبان:

```moonbit
// ساخت نمونهٔ سرویس با ذخیره‌سازی پیش‌فرض کپچا در حافظه
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// یا به‌صورت صریح یک ذخیره‌سازی سفارشی کپچا (مانند @captcha_vk.VkCaptchaStore) را وارد کنید
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

اجرای آزمون یکپارچهٔ سرتاسری برای تأیید بررسی سلامت، کپچا، RPC گروهی، ارسال جریان‌ای و رابط‌های کاوش:

```bash
moon test demo/app
```

## توضیح رابط‌ها

- `DEFAULT_BODY_LIMIT`: سقف پیش‌فرض حجم بدنهٔ درخواست به بایت، به‌طور ثابت 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ساخت یک `@srv.Service` کامل با ذخیره‌سازی کپچا در حافظه؛ در صورت عدم ارائهٔ نمک با طول معتبر، به‌طور خودکار مقدار تصادفی تولید می‌شود
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ساخت سرویس مسیریابی با هر بک‌اندی که `@captcha.Store` را پیاده‌سازی می‌کند، و اتصال به‌ترتیب بررسی سلامت، روت‌های RPC تولیدشده و `CaptchaLayer`، `CookieI`، `BodyLimit`، `Cors`، `RealIp`، `TraceLog`
- `reset_demo_state()`: بازنشانی وضعیت ذخیره‌سازی کارهای انجام‌نشده در حافظهٔ نمونه (برای جداسازی آزمون)
