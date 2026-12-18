# hix/cookie/psl

تحلیل دامنهٔ قابل ثبت مبتنی بر فهرست پسوند عمومی و گسترش سیاست دامنهٔ Cookie.

با استفاده از کتابخانهٔ قوانین داخلی، پسوندهای عمومی چندسطحی را برمی‌دارد و پورت و کاراکترهای غیرمعتبر را اعتبارسنجی می‌کند و برای [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) سیاست `CookieDomain` را برای اشتراک‌گذاری خودکار Cookie در سراسر زیردامنه‌ها فراهم می‌کند.

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

استخراج خودکار دامنهٔ قابل ثبتِ درخواست و اشتراک‌گذاری Cookie دستگاه:

```moonbit
// به‌طور خودکار دامنهٔ Cookie را برای api.example.com.cn به example.com.cn تنظیم می‌کند
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// تحلیل و اعتبارسنجی جداگانهٔ دامنهٔ قابل ثبت
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## توضیح رابط

- `auto_tld()`: سیاست `@cookie.CookieDomain` را برمی‌گرداند که eTLD+1 را به‌طور پویا بر اساس دامنهٔ درخواست محاسبه می‌کند؛ در صورت مواجهه با دامنهٔ تک‌برچسبی، IP یا پسوند عمومی خالص، به Host-Only بازمی‌گردد
- `fixed(domain)`: اعتبارسنجی می‌کند که ورودی یک دامنهٔ قابل ثبت معتبر و غیر از پسوند عمومی است یا خیر؛ در صورت تأیید، یک `@cookie.CookieDomain` ثابت می‌سازد، در غیر این‌صورت `@cookie.CookieError::BadDomain` را پرتاب می‌کند
- `registrable_domain(host)`: eTLD+1 مرتبط با نام میزبان نرمال‌شده (حذف پورت، نقطهٔ پایانی و تبدیل به حروف کوچک) را تحلیل می‌کند؛ اگر ورودی IP، localhost، پسوند عمومی خالص یا دارای سینتاکس نامعتبر باشد، مقدار `None` را برمی‌گرداند
