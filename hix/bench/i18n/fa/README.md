# hix/bench

مجموعهٔ آزمون‌های میکروبنچمارک و عملکرد زمان‌بندی سرتاسری فریم‌ورک RPC `hix`، شامل رمزگذاری و رمزگشایی پروتکل سیمی، رمزگذاری کوکی و توزیع درخواست‌های هم‌زمان سمت سرور، همراه با مقایسه با پیاده‌سازی مرجع بومی Rust به نام `hix`.

مؤلفه‌های اصلی را در [hix/core](https://github.com/anydb-run/api/tree/main/hix/core)، [hix/wire](https://github.com/anydb-run/api/tree/main/hix/wire) و [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ببینید.

## نحوهٔ اجرا

اجرای بنچمارک نسخهٔ release در محیط Native یا Wasm-GC:

```bash
moon run --release --target native hix/bench
moon run --release --target wasm-gc hix/bench
```

اجرای مجموعهٔ کامل بنچمارک‌ها در محیط‌های Native، Wasm-GC و گروه مقایسهٔ Rust و نمایش خروجی خلاصه:

```bash
bun ./hix/bench/script/run.js
```

## موارد ارزیابی

- `frame_encode_16` / `frame_encode_into_16`: رمزگذاری مستقل فریم‌های پاسخ دسته‌ای و رمزگذاری با استفادهٔ مجدد از بافر
- `frame_decode_16` / `frame_decode_view_16`: رمزگشایی کامل فریم‌های پاسخ دسته‌ای و پیمایش نمای بدون کپی‌برداری
- `call_li_roundtrip_8`: رمزگذاری و رمزگشایی `icode` درخواست‌های دسته‌ای `CallLi` و بازگشت برای اعتبارسنجی پارامترها
- `b64url_roundtrip_64`: توان عملیاتی رمزگذاری و رمزگشایی base64url برای کوکی دستگاه
- `rpc_unary_1` / `rpc_batch_8` / `rpc_stream_16`: زمان‌بندی سرتاسری برای یک فراخوانی تک‌تایی، فراخوانی‌های دسته‌ای هم‌زمان و ارسال جریان‌ای سمت سرور
- `cookie_i_existing`: زمان کل مسیر RPC با اتصال واسط‌افزار `CookieI` و همراه داشتن کوکی معتبر دستگاه
