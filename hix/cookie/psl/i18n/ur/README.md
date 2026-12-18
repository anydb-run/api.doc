# hix/cookie/psl

عوامی پسوند فہرست پر مبنی قابلِ رجسٹریشن ڈومین کی تشریح اور کوکی ڈومین حکمتِ عملی کی توسیع۔

اندرونی قواعدِ ذخیرے کی مدد سے کثیرِ سطحی عوامی پسوند ہٹائیں، پورٹ اور غیر قانونی حروف کی جانچ کریں، اور [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) کے لیے کثیرِ ذیلی ڈومینز میں کوکیز خودکار طور پر شیئر کرنے والی `CookieDomain` حکمتِ عملی فراہم کریں۔

## استعمال کی مثال

`moon.pkg` میں شامل کریں:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

درخواست کے قابلِ رجسٹریشن ڈومین کو خودکار طور پر اخذ کریں اور آلے کی کوکی شیئر کریں:

```moonbit
// api.example.com.cn کے Cookie Domain کو خودکار طور پر example.com.cn مقرر کریں
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// قابلِ رجسٹریشن ڈومین کو الگ تشریح اور جانچیں
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## انٹرفیس کی وضاحت

- `auto_tld()`: درخواست کے ڈومین کی بنیاد پر متحرک طور پر حساب شدہ قابلِ رجسٹریشن ڈومین eTLD+1 کے مطابق `@cookie.CookieDomain` حکمتِ عملی واپس کرتا ہے؛ واحدِ ٹیگ ڈومین، IP یا محضِ عوامی پسوند کی صورت میں Host-Only پر واپس آ جاتا ہے
- `fixed(domain)`: یہ جانچتا ہے کہ آیا ان پٹ ایک قانونی اور غیرِ عوامی پسوند والا قابلِ رجسٹریشن ڈومین ہے؛ درست ہونے پر ایک مستقل `@cookie.CookieDomain` تشکیل دیتا ہے، ورنہ `@cookie.CookieError::BadDomain` خارج کرتا ہے
- `registrable_domain(host)`: معیاری ہوسٹ نام (پورٹ، آخری نقطہ ہٹا کر اور چھوٹے حروف میں تبدیل کر کے) سے متعلق eTLD+1 تشریح کرتا ہے؛ اگر ان پٹ IP، localhost، محضِ عوامی پسوند یا غیر قانونی نحو رکھتا ہو تو `None` واپس کرتا ہے
