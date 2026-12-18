# bench

کتابخانهٔ کمکی برای ریزسنجی عملکرد، قابل اشتراک‌گذاری بین زیربسته‌ها؛ شامل تایمر میانهٔ تطبیقی، سازندهٔ دادهٔ آزمایشی قطعی و ابزار قالب‌بندی شاخص‌های JSON است و از اهداف Native، Wasm، Wasm-GC و JS پشتیبانی می‌کند.

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/bench" @bench_util,
}
```

از تایمر میانهٔ تطبیقی برای اندازه‌گیری زمان هسته‌های همگام و ناهمگام استفاده کنید و شاخص‌های ساختارمند یکپارچه را خروجی بگیرید:

```moonbit
// آماده‌سازی برش ورودی قطعی و اجرای ریزسنجی تطبیقی
let payload = @bench_util.make_bytes(4096)
let (us, sink) = @bench_util.measure_us(() => payload[0].to_int(), max_iters=2048)

// خروجی‌گیری شاخص‌های JSON به‌شکل نرخ انتقال بایت
let metric = @bench_util.metric_bytes("hash_4k", us, payload.length())
```

## توضیحات رابط

### زمان‌سنجی میانهٔ تطبیقی

- `measure_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?, min_iters?)`: با یک مرحلهٔ گرم‌کردن یا بودجهٔ زمانی، تعداد تکرارها را تنظیم کرده و `(median_us, xor_sink)` را برمی‌گرداند
- `measure_async_us(f, max_iters?, cal_us?, samples?, slow_us?, slow_iters?, med_us?, med_iters?)`: زمان میانهٔ میکروثانیه‌ای هر دور از بار کاری ناهمگام را اندازه‌گیری می‌کند

### دادهٔ قطعی و شاخص‌های JSON

- `make_bytes(length, mul?, add?)` / `make_fixedarray(length, mul?, add?)`: دنباله‌های بایتی شبه‌تصادفی قابل تکرار را برای سراسر آزمایش‌های ریزسنجی تولید می‌کنند
- `metric_us(id, us)` / `metric_bytes(id, us, bytes)` / `metric_pair(id, ours_us, ref_us, bytes)`: اشیاء JSON استاندارد برای نتایج ریزسنجی می‌سازند

کد منبع و آزمایش‌ها را در [bench](https://atomgit.com/anydb/api/tree/main/bench) ببینید.
