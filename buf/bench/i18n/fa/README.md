# buf/bench

مجموعهٔ معیارهای بافر بایتی پربازده و اسکن بدون کپی که [buf](https://github.com/anydb-run/api/tree/main/buf) (`ByteBuf` و `ReadBuf`) را با `@buffer.Buffer` کتابخانهٔ استاندارد، `BytesView` و پیاده‌سازی‌های تحلیل مقادیر مقایسه می‌کند.

## نحوهٔ اجرا

اجرای معیارهای نسخهٔ release در محیط Native یا Wasm-GC:

```bash
moon run --release --target native buf/bench
moon run --release --target wasm-gc buf/bench
```

اجرای اسکریپت معیار و خروجی نمودار مقایسه‌ای یا تحلیل نقاط داغ:

```bash
bun ./buf/bench/script/run.js
bun ./buf/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js buf/bench
./tool/wat.js buf/bench
```

## موارد ارزیابی

- `push_u32_le_4k` / `push_u64_le_4k`: نوشتن دسته‌ای اعداد صحیح بدون علامت ۳۲ بیتی و ۶۴ بیتی به ترتیب little-endian
- `push_bytes_64k` / `push_utf8_4k`: الحاق برش‌های بایتی بزرگ و نوشتن رشته‌های ASCII/UTF-8 با کدگذاری
- `frame_mux_4k`: چندتایی‌نویسی بسته‌های باینری چندفریمی با بازگرداندن طول (`patch_uint32_le`)
- `find_byte_4k` / `find_crlf_4k`: اسکن پرسرعت یک بایت (`\n`) و کاراکترهای خط‌جدید (`\r\n`) در `ReadBuf`
- `parse_i64_64x18`: تحلیل دسته‌ای اعداد صحیح اعشاری ASCII با `ReadBuf::parse_ascii_int64`
