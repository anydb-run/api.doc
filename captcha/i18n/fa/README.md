# captcha

کتابخانهٔ تولید و اعتبارسنجی کد تأیید با ذرات نورانیِ قابل‌انتخاب، که هم‌زمان اهداف Native، Wasm، Wasm-GC و JS را پشتیبانی می‌کند.

تصویر چالش به‌صورت یک انیمیشن پویای WebP رندر می‌شود؛ این فرایند درون‌زا به [webp](https://github.com/anydb-run/api/tree/main/webp) وابسته است تا کدگذاری انیمیشن با‌اتلاف را انجام دهد و از طریق [blake3](https://github.com/anydb-run/api/tree/main/blake3) برای اشتقاق کلیدِ تعیین‌شده و جریان شبه‌تصادفی WyRand، از سازگاری مناطق برخوردِ بدون حالت با پیاده‌سازی Rust در سطح هر مختصات اطمینان حاصل می‌کند.

## نمونه استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/captcha",
}
```

کد تأیید را تولید کنید، راهنمای تعاملی را رندر کنید و کلیک کاربر را به‌صورت هم‌زمان ذخیره و اعتبارسنجی کنید:

```moonbit
// روش تابع خالص بدون I/O (مناسب برای حالتی که میزبان کنترل ذخیره‌سازی هم‌زمان را بر عهده دارد)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// میزبان داده‌ها را به‌صورت هم‌زمان در حافظهٔ پایدار می‌نویسد و هنگام اعتبارسنجی seed را به‌صورت اتمی حذف می‌کند، سپس مختصات کلیک را بررسی می‌کند
@captcha.verify_clicks(cfg, salt, seed, clicks)

// روش Store هم‌زمان (پشتیبانی از تعلیق کوروتین و اتصال به حافظهٔ پایدار سمت سرور)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// چالش را تولید کنید و به‌صورت هم‌زمان در store بنویسید (با زمان انقضاء در حد ثانیهٔ ttl_s~)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips شامل شکل‌های راهنمای SVG به‌ترتیب است و ch.rounds[0].webp جریان بایتی WebP پویا را در بر می‌گیرد

// هنگام اعتبارسنجی، مصرفِ اتمی del(seed) آغاز می‌شود و پس از تأیید، seed باطل می‌شود
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

با استفاده از تابعی مستقل، منطقهٔ برخورد را استخراج کنید یا یک چالش تک‌دوره‌ای تولید کنید:

```moonbit
// فقط نقاط اعتبارسنجی را استخراج کنید، بدون اجرای رندر تصویر
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// شکل‌های تعاملی و WebP پویای دورهٔ مشخص‌شده را به‌صورت مستقل رندر کنید
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## توضیحات رابط

### قرارداد حافظهٔ پایدار هم‌زمان

- `Store`: ویژگی ذخیره‌سازی وضعیت چالشِ یک‌بارمصرف و هم‌زمانِ کوروتین‌ها؛ شامل `async fn put(Self, Bytes, ttl_s~ : Int32)` (نوشتن seed و زمان انقضاء برحسب ثانیه) و `async fn del(Self, Bytes) -> Bool` (حذف اتمی و بازگرداندن وضعیت معتبر بودن seed)
- `MemStore(max_entries?, now_ms?)`: پیاده‌سازی مرجع `Store` با نگاشت حافظه، که حداکثر تعداد ورودی‌ها و فراخوانی سفارشی ساعت را پشتیبانی می‌کند

### ورودی‌های تولید و اعتبارسنجی

- `Config` / `Config::default()`: تنظیمات عرض و ارتفاع بوم، کیفیت کدگذاری، زمان انقضاء، تعداد دوره‌ها و تلرانس برخورد
- `create_challenge(cfg, salt, seed)`: تابع خالص بدون I/O که `Challenge` شامل تمام دوره‌ها را تولید می‌کند
- `verify_clicks(cfg, salt, seed, clicks)`: تابع خالص بدون I/O که مختصات کلیک و وضعیت برخورد با دایره‌ها را بدون تخصیص اضافی اعتبارسنجی می‌کند
- `Captcha(store, salt, config?)`: `salt` مربوط به استقرار، `Config` اختیاری و بستر ذخیره‌سازی را به‌هم متصل می‌کند و پارامترها را اعتبارسنجی می‌کند
- `Captcha::create_with_seed(seed)`: به‌صورت هم‌زمان `Challenge` را تولید می‌کند و از طریق `put(seed, ttl_s~)` آن را در `store` می‌نویسد
- `Captcha::verify(seed, clicks)`: فراخوانی مصرفِ اتمی `del(seed)` را آغاز می‌کند و مختصات کلیک را اعتبارسنجی می‌کند
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: بر اساس الگوریتم چیدمانِ تعیین‌شده، تمام `Target`ها (مرکز دایره و شعاع برخورد) را بازمی‌گرداند و بررسی می‌کند که مختصات درون آن‌ها قرار دارد یا خیر
- `generate_round(cfg, salt, seed, round_idx)`: تصویر `Round` و راهنمای SVG مربوط به یک دورهٔ منفرد را به‌صورت مستقل رندر می‌کند

### ثابت‌ها و خطاها

- `SALT_LEN`، `SEED_LEN`، `DEFAULT_TTL_S`، `DEFAULT_MAX_SEEDS`، `MAX_ROUND`: به‌ترتیب طول salt، طول seed، زمان اعتبار پیش‌فرض، حداکثر تعداد seedهای کش‌شدهٔ پیش‌فرض و محدودیت حداکثر تعداد دوره‌ها
- `CaptchaError`: شامل `InvalidConfig`، `InvalidRound`، `InvalidLength`، `VerifyFail`، `Expired`، `WebpEncode` و `StoreError(String)` است و روش `message()` را ارائه می‌دهد

## طراحی معماری

- اشتقاق رمزنگاریِ تعیین‌شده: از `hash_uint64_block` در [blake3](https://github.com/anydb-run/api/tree/main/blake3) استفاده می‌شود تا seed درون رجیسترهای اسکالر و بدون تخصیص منابع اشتقاق شود؛ ترکیب آن با `WyRand` سازگاری مختصات برخورد را در بسترهای مختلف تضمین می‌کند
- پس‌زمینهٔ نور آسمانی و پردازش دسته‌ای ذرات: توزیع ذرات با محاسبهٔ پیش‌ساختهٔ مؤلفه‌های فاز سینوس و کسینوس در قالب یک آرایهٔ ساختار انجام می‌شود. بستر Native با استفاده از گسترش‌های C/SIMD، شتاب‌دهی NEON برای ARM64 و AVX2 برای x86_64 را در رندر نور آسمانی و ترکیب بدون‌شاخهٔ لکه‌های نوری تسریع می‌کند؛ سایر بسترها مسیرهای اسکالر یا SWAR را اجرا می‌کنند و محدوده‌های نامرئی را بر اساس جعبهٔ محاصره حذف می‌کنند

## ارزیابی عملکرد

${ ./bench.md }

پیکربندی برنامهٔ معیار و تحلیل زمان اجرا در [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) قرار دارد.
