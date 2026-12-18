# demo/cf

نمونهٔ بک‌اند برای اجرای RPC دودویی و رابط کپچا بر بستر Wasm-GC در Cloudflare Workers، مبتنی بر [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) و شامل شناسایی گره‌های PostgreSQL و Valkey از طریق `cloudflare:sockets` (بدون میزبانی فایل‌های ایستا).

درخواست‌های پویا از طریق پلِ callback غیر-JSPI به کوَرین‌های MoonBit عبور می‌کنند تا مسیریابی کسب‌وکار و failover چندگره‌ای را به‌طور یکسان با ورودی بومی (native) پیاده کنند.

برای هماهنگ‌سازی فرانت‌اند (مثلاً `Captcha.hix`)، در مسیر `~/rs/any/webc` دستور `bun dev` را اجرا کرده و از `bun demo/cf/dev.js` که به‌صورت پیش‌فرض بر روی پورت `18762` گوش می‌دهد، استفاده کنید.

## معماری و استفاده مجدد

- کتابخانه سازگاری پراب چندهدفه [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): تجزیه `PG_URL` و `VK_URL` و منطق شناسایی چندگره را کپسوله‌سازی می‌کند تا این نمونه و [demo/native](https://github.com/anydb-run/api/tree/main/demo/native) هر دو از آن استفاده کنند
- چسب ورودی [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): هنگام اولیه‌سازی ماژول، `@cf_sock.init_cf_sockets()`، `@demo_db.register()` و کارخانه مسیریابی را ثبت می‌کند و `cf_on` و `http_start` را به میزبان صادر می‌کند
- ورودی پل سکت [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): `cloudflare:sockets` بر بستر پل HTTP خالص نصب شده و [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) درخواست‌ها را مستقیماً به لایهٔ پل تحویل می‌دهد
- اسکریپت‌های عمومی و ابزارهای کمکی تست: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) مسئول رمزگذاری و رمزگشایی فریم‌های باینری و تجزیه شناسه‌های تابع است، [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) دایرکتوری اجرای `workerd` را می‌سازد و [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) خدمات شبیه‌سازی محلی فراهم می‌کند

## بهینه‌سازی عملکرد و حجم

- دستورهای SIMD128 درون‌خطی: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) در اهداف `wasm` و `wasm-gc`، [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm) را فعال می‌کند و با کمک دستورهای برداری `@simd` بازیابی بایت‌های بافر را تسریع می‌کند
- تنظیمات پیش‌فرض بهینه‌سازی یکپارچه: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) و [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) مجموعه ویژگی‌های پشتیبانی‌شده توسط Cloudflare Workers را مدیریت می‌کنند و [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) و [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js) آن‌ها را به‌طور پیش‌فرض فعال می‌کنند
- تعادل میان حذف در انتشار و اشکال‌زدایی: ساخت Release با `--closed-world`، `--type-finalizing`، `--type-merging`، `--optimize-casts`، `--gufa-optimizing`، `-Oz` و `--strip-*` بخش‌های اشکال‌زدایی را حذف می‌کند؛ ساخت Debug با `-O1 -g` نمادهای اشکال‌زدایی را حفظ می‌کند و اسکریپت با `--opt` امکان جایگزینی سطح بهینه‌سازی را فراهم می‌کند
- بهینه‌سازی رشته‌ها در زمان لینک: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) گزینه‌های `use-js-builtin-string` و `imported-string-constants` را فعال می‌کند و همراه با `wasm_esm_integration_builtins` حجم پل‌های رشته‌ای را کاهش می‌دهد

## توضیحات پیکربندی

- نام Worker هدف: `CF_NAME` را در فایل محلی `demo/cf/conf/cf/CF.js` صادر کنید، یا با متغیر محیطی `CF_WORKER_NAME` آن را جایگزین کنید؛ در صورت پیکربندی‌نشده، به [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js) بازخواهد گشت
- اعتبارات رابط: `CF_TOKEN` و `CF_ID` را در `~/.config/token/cf.js` صادر کنید
- کشف پایگاه‌داده و کش: در `demo/cf/conf/cf/env.js` یا متغیرهای محیطی، `PG_URL` و `VK_URL` را تنظیم کنید؛ در صورت استفاده از چند گره هم‌رده، آن‌ها را با کامای انگلیسی از هم جدا کنید. فایل [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) این مقادیر را به‌عنوان `secret_text` شناسایی و برای اتصال آپلود می‌کند

```sh
# نمونه رشته اتصال چندگره‌ای
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## اجرا و استقرار

```sh
# اجرای آزمون‌های end-to-end شامل demo/native و demo/cf (تأیید SIMD128، RPC، کپچا و failover)
bun test ./demo/test.js

# راه‌اندازی سرویس توسعهٔ workerd محلی (پیش‌فرض: گوش دادن بر http://127.0.0.1:18762)
bun demo/cf/dev.js

# کامپایل خروجی‌ها به‌جدا با سطوح بهینه‌سازی Debug و Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# بسته‌بندی و بهینه‌سازی، آپلود و استقرار روی Cloudflare Workers و اجرای بررسی آنلاین
bun demo/cf/dist.js
```
