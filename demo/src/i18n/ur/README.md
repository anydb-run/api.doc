# demo/app

کراس ٹارگٹ فل اسٹیک نمونہ ایپلیکیشن کا مرکزی روٹنگ اسیمبلی پیکیج، جو Native اور Cloudflare Workers دونوں ماحول میں چلتا ہے۔

کوڈ جنریٹر سے تیار `/todo` اور `/probe` RPC سروسز، ہیلتھ چیکنگ اینڈ پوائنٹ `/health`، کلک کیپچا، ڈیوائس کوکیز، درخواست باڈی لمٹنگ، CORS، حقیقی IP ریزولوشن اور ٹریس لاگنگ مڈل ویئر کو یکجا کرتا ہے۔

نمونہ انٹرفیس کی تعریفیں [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) اور [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) میں دیکھیں؛ جنریٹ شدہ کوڈ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) میں موجود ہے۔

## استعمال کی مثال

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

روٹنگ سروس بنائیں اور اسے ہوسٹ HTTP سرور پر لگائیں:

```moonbit
// ڈیفالٹ میموری کیپچا اسٹوریج استعمال کرتے ہوئے سروس انسٹانس بنائیں
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// یا واضح طور پر حسبِ ضرورت کیپچا اسٹوریج پاس کریں (مثلاً @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

تمام پلیٹ فارمز کی انٹیگریشن ٹیسٹ چلا کر ہیلتھ چیکنگ، کیپچا، بچھ RPC، اسٹریمنگ پش اور پروب انٹرفیس کی تصدیق کریں:

```bash
moon test demo/app
```

## انٹرفیس کی وضاحت

- `DEFAULT_BODY_LIMIT`: درخواست باڈی کی ڈیفالٹ بائٹ حد، جو مستقل 1 MiB ہے
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: میموری کیپچا اسٹوریج استعمال کرتے ہوئے مکمل `@srv.Service` بناتا ہے؛ اگر درست لمبائی والا سالٹ فراہم نہ کیا جائے تو خودکار طور پر بے ترتیب طریقے سے تیار کیا جاتا ہے
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: کسی بھی `@captcha.Store` نفاذ والے اسٹوریج بیک اینڈ کے ساتھ روٹنگ سروس بناتا ہے، اور بالترتیب ہیلتھ چیکنگ، جنریٹ شدہ RPC روٹس، نیز `CaptchaLayer`، `CookieI`، `BodyLimit`، `Cors`، `RealIp` اور `TraceLog` لگاتا ہے
- `reset_demo_state()`: نمونے کی میموری میں ٹو ڈو اسٹوریج کی حالت ری سیٹ کرتا ہے (ٹیسٹ آئسولیشن کے لیے)
