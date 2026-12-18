# hix/captcha

`hix` RPC سرور کے لیے کلک وریفکیشن مڈل ویئر اور وائر پروٹوکول کی قفص بندی۔

HTTP روٹ مڈل ویئر منسلک کرنے کے بعد خودکار طور پر `POST /captcha` ذریعے سوال بھیجتا ہے، اور جب RPC پروسیسنگ فنکشن `extract_captcha` کو کال کرتا ہے تو بچھ وار درخواست کے ایکسٹینشن پیلوڈ سے صارف کے کلک کوآرڈینیٹس ڈیکوڈ کرتا ہے، بنیادی سطح کی تصدیق کال کرتا ہے، اور ناکامی یا معلومات کی عدم موجودگی کی صورت میں خودکار طور پر نیا سوال اور `Captcha` اسٹیٹ فریم بھیجتا ہے۔

بنیادی سطح کے پارٹیکل وریفکیشن انجن کے لیے [captcha](https://github.com/anydb-run/api/tree/main/captcha) دیکھیں؛ Valkey/Redis پر مبنی بے حالت سیڈ اسٹوریج کے لیے [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk) دیکھیں۔

## استعمال کی مثال

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

وریفکیشن مڈل ویئر منسلک کریں اور محفوظ RPC اینڈ پوائنٹس پر تصدیق اخذ کریں:

```moonbit
// بنیادی سطح کے وریفکیشن انسٹانس کو انیشلائز کریں اور مڈل ویئر منسلک کریں (ڈیفالٹ طور پر POST /captcha کو سننے کے لیے)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// انسانی جانچ درکار RPC انٹرفیس کے اندر ایکسٹریکٹر کو کال کریں
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## انٹرفیس کی وضاحت

### مڈل ویئر اور ایکسٹریکٹر

- `DEFAULT_CAPTCHA_PATH`: چیلنج بنانے کا ڈیفالٹ روٹ پاتھ `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: کلک جواب کے ایکسٹینشن پیلوڈ کی زیادہ سے زیادہ اجازت شدہ بائٹس
- `CaptchaLayer(cap, path?)`: `@srv.Layer` کو نافذ کرتا ہے، `POST <path>` کو روکتا ہے، `icode` کوڈڈ چیلنج واپس کرتا ہے اور `Cache-Control: no-store` مقرر کرتا ہے، نیز زیریں سطح کے RPC کے لیے تصدیقی بیک اینڈ شامل کرتا ہے
- `Captcha()`: وریفکیشن پاس ہونے کی نشاندہی کرنے والا ٹائپ
- `extract_captcha(ctx)`: `ctx.captcha_answer()` سے کلک جواب ڈیکوڈ کرتا ہے اور تصدیق کرتا ہے (ایک ہی بچھ وار میں صرف ایک بار تصدیق ہوتی ہے)؛ جواب موجود نہ ہونے یا تصدیق ناکام ہونے پر نیا چیلنج بناتا ہے اور کوڈڈ پیلوڈ کے ساتھ `Status(Captcha, ...)` خارج کرتا ہے

### وائر پروٹوکول اور انکوڈنگ معاون افعال

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: 16 بائٹس طویل وریفکیشن سیڈ کا پیئر ٹائپ
- `WireKind` / `WireRound` / `WireChallenge`: فرنٹ اینڈ کے `Captcha.hix` سے ہم آہنگ چیلنج وائر پروٹوکول اسٹرکچرز، جو `icode_encode()` اور `icode_decode(bytes, limit?)` کو سپورٹ کرتے ہیں
- `ClickAnswer`: فرنٹ اینڈ کے جمع کرائے گئے جواب کا اسٹرکچر، جس میں `seed` اور `clicks` کوآرڈینیٹس کا ایری شامل ہے
- `encode_challenge(ch)`: `@captcha.Challenge` کو `WireChallenge` میں تبدیل کرکے بائٹس میں انکوڈ کرتا ہے
- `decode_click_answer(bytes)`: کلائنٹ کے جواب کو ڈیکوڈ کرکے `(seed, Array[@captcha.Click])` واپس کرتا ہے
