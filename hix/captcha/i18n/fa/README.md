# hix/captcha

میان‌افزار کپچای انتخابی (نقطه‌گذاری) و بسته‌بندی پروتکل سیمی برای سرور RPC `hix`.

پس از اتصال میان‌افزار مسیریابی HTTP، به‌طور خودکار ارسال سؤال از طریق `POST /captcha` را مدیریت می‌کند؛ هنگام فراخوانی `extract_captcha` در تابع پردازش RPC، مختصات کلیک کاربر را از بار گسترش‌یافتهٔ درخواست دسته‌ای رمزگشایی، بررسی لایهٔ پایین را فراخوانی و در صورت شکست یا فقدان داده، به‌طور خودکار سؤال جدید و فریم وضعیت `Captcha` را ارسال می‌کند.

موتور کپچای ذره‌ای لایهٔ پایین را در [captcha](https://github.com/anydb-run/api/tree/main/captcha) و ذخیره‌سازی بذر بدون حالت بر پایهٔ Valkey/Redis را در [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) ببینید.

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

میان‌افزار کپچا را متصل کرده و در نقاط پایانی RPC محافظت‌شده آن را استخراج و بررسی کنید:

```moonbit
// نمونهٔ کپچای لایهٔ پایین را اولیه‌سازی و میان‌افزار را متصل کنید (به‌طور پیش‌فرض روی POST /captcha گوش می‌دهد)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// درون رابط‌های RPC که به بررسی انسان-ماشین نیاز دارند، استخراج‌کننده را فراخوانی کنید
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## توضیح رابط‌ها

### میان‌افزار و استخراج‌کننده

- `DEFAULT_CAPTCHA_PATH`：مسیر مسیریابی پیش‌فرض تولید چالش `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`：حداکثر بایت مجاز برای بار گسترش‌یافتهٔ پاسخ کلیک
- `CaptchaLayer(cap, path?)`：پیاده‌سازی `@srv.Layer`؛ درخواست `POST <path>` را متوقف کرده، چالش کدگذاری‌شده با `icode` را برمی‌گرداند و `Cache-Control: no-store` را تنظیم می‌کند؛ همچنین بک‌اند بررسی را به RPC‌های پایین‌دستی تزریق می‌کند
- `Captcha()`：نوع نشانگر موفقیت کپچا
- `extract_captcha(ctx)`：پاسخ کلیک را از `ctx.captcha_answer()` رمزگشایی و بررسی می‌کند (در هر دسته فقط یک‌بار)؛ در صورت فقدان یا شکست بررسی، چالش جدیدی ایجاد و `Status(Captcha, ...)` با بار کدگذاری‌شده پرتاب می‌کند

### پروتکل سیمی و کمکی‌های کدگذاری

- `Seed16(bytes)` / `Seed16::try_new(bytes)`：نوع بسته‌بندی بذر کپچای ثابت‌طول 16 بایتی
- `WireKind` / `WireRound` / `WireChallenge`：ساختارهای پروتکل سیمی چالش هم‌تراز با `Captcha.hix` فرانت‌اند؛ پشتیبانی از `icode_encode()` و `icode_decode(bytes, limit?)`
- `ClickAnswer`：ساختار پاسخ ارسالی از فرانت‌اند، شامل `seed` و آرایهٔ مختصات `clicks`
- `encode_challenge(ch)`：`@captcha.Challenge` را به `WireChallenge` تبدیل و به بایت کدگذاری می‌کند
- `decode_click_answer(bytes)`：پاسخ کلاینت را رمزگشایی کرده و `(seed, Array[@captcha.Click])` برمی‌گرداند
