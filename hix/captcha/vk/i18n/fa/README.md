# hix/captcha/vk

پشتیبان ذخیره‌سازی بذر کپچای کلیکِ بدون حالت، مبتنی بر Redis / Valkey.

ویژگی `Store` در [captcha](https://github.com/anydb-run/api/tree/main/captcha) را پیاده‌سازی می‌کند؛ بذر شصت‌وشش‌مبنای چالش‌های صادرشده را با کلیدی دارای TTL در Valkey یا Redis می‌نویسد و هنگام تأیید، حذف اتمیک را برای جلوگیری از بازپخش اجرا می‌کند. این راهکار برای سرویس‌های چندنمونه‌ای و استقرار بدون حالت در Cloudflare Workers مناسب است.

برای میانه‌افزار کپچا و بسته‌بندی پروتکل خطی، به [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) و برای کلاینت Valkey، به [vk](https://github.com/anydb-run/api/tree/main/vk) مراجعه کنید.

## نمونه استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

هر نمونه کلاینتی که `@vk_client.Executor` را پیاده‌سازی می‌کند را برای ساخت ذخیره‌سازی و اتصال به سرویس کپچا پاس دهید:

```moonbit
// ساخت ذخیره‌سازی با کلاینت Valkey یا کلاینت Peer (پیش‌فرض پیشوند کلید «cap:» است)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## توضیحات رابط

- `VkCaptchaStore(exec, prefix?)`: یک ذخیره‌سازی کپچا مبتنی بر `@vk_client.Executor` می‌سازد؛ پیشوند پیش‌فرض کلید `"cap:"` است.
- `Store::put(seed, ttl_s~)`: دستور `SET <prefix><hex_seed> 1 EX <ttl_s>` را اجرا کرده و بذرِ در انتظار تأیید را می‌نویسد.
- `Store::del(seed)`: دستور `DEL <prefix><hex_seed>` را اجرا می‌کند، بذر را مصرف کرده و وجود آن را برمی‌گرداند؛ تمامی خطاهای انتقال یا پروتکل در لایهٔ پایه به‌طور یکنواخت به `StoreError` تبدیل می‌شوند.
