# hix/captcha/vk

Redis / Valkey پر مبنی بے حالت کلک کیپچا سید اسٹوریج بیک اینڈ۔

[captcha](https://github.com/anydb-run/api/tree/main/captcha) کی `Store` خصوصیت کو نافذ کرتا ہے، جو جاری شدہ چیلنجوں کے ہیکساڈیسیمل سیدز کو TTL والی کلیدوں کے ذریعے Valkey یا Redis میں لکھتا ہے، اور تصدیق کے وقت ری پلے سے بچاؤ کے لیے ایٹامک ڈیلیشن انجام دیتا ہے؛ یہ کثیر انسٹنس سروسز اور Cloudflare Workers کی بے حالت ڈیپلائمنٹ کے لیے موزوں ہے۔

کیپچا مڈل ویئر اور لائن پروٹوکول انکیپسولیشن کے لیے [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) دیکھیں، Valkey کلائنٹ کے لیے [vk](https://github.com/anydb-run/api/tree/main/vk) دیکھیں۔

## استعمال کا نمونہ

`moon.pkg` میں درآمد کریں:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` کو نافذ کرنے والا کوئی بھی کلائنٹ انسٹانس دے کر اسٹوریج بنائیں اور اسے کیپچا سروس سے جوڑیں:

```moonbit
// Valkey کلائنٹ یا Peer کلائنٹ سے اسٹوریج بنائیں (ڈیفالٹ کلید پریفکس "cap:" ہے)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## انٹرفیس کی وضاحت

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` پر مبنی کیپچا اسٹوریج بناتا ہے، ڈیفالٹ کلید پریفکس `"cap:"`
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` چلا کر تصدیق کے منتظر سید کو لکھتا ہے
- `Store::del(seed)`: `DEL <prefix><hex_seed>` چلا کر سید کو ختم کرتا ہے اور اس کی موجودگی واپس کرتا ہے، نچلے سطح کے ٹرانسمیشن یا پروٹوکول ایکسپٹیشنز کو یکساں طور پر `StoreError` میں تبدیل کیا جاتا ہے
