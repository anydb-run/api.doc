# crc

کتابخانه‌ای برای محاسبهٔ CRC که کاملاً با MoonBit پیاده‌سازی شده و هم‌زمان اهداف Native، Wasm-GC، Wasm و JS را پشتیبانی می‌کند.

الگوریتم‌های داخلی CRC16-XMODEM و CRC16-CCITT-FALSE، همچنین CRC32 و CRC32C با بهینه‌سازی جدول‌یابی موازی، را دربر می‌گیرد و رابط‌های محاسبه‌گر افزایشی جریانی و ادغام ماتریس GF(2) را فراهم می‌کند.

## نمونهٔ استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/crc",
}
```

محاسبهٔ یک‌باره یا محاسبهٔ افزایشی تکه‌به‌تکه و ادغام مجموع‌های بررسی:

```moonbit
// محاسبهٔ یک‌بارهٔ CRC16-XMODEM، CRC32 و CRC32C
let sum16 = @crc.crc16_xmodem(b"123456789")
let sum32 = @crc.crc32(b"123456789")
let sum32c = @crc.crc32c(b"123456789")

// پس از محاسبهٔ افزایشی تکه‌به‌تکه، بازنشانی و استفادهٔ مجدد
let hasher = @crc.Crc32::castagnoli()
hasher.update(b"hello ")
hasher.update(b"world")
let combined = hasher.finalize()
hasher.reset()

// ادغام مجموع‌های بررسی دو بخش داده بدون نیاز به دادهٔ اصلی
let merged = @crc.crc32c_combine(@crc.crc32c(b"hello "), @crc.crc32c(b"world"), 5)
let _ = (sum16, sum32, sum32c, combined, merged)
```

## الگوریتم‌ها و ویژگی‌ها

- تمامی رابط‌ها `BytesView` را می‌پذیرند و خواندن برشی بدون نیاز به کپی است
- CRC32 و CRC32C از حلقهٔ اصلی مبتنی بر جدول‌یابی برشی استفاده می‌کنند و در هر تکرار چند بایت را هم‌زمان پردازش می‌کنند تا توان‌بالای داده‌های حجیم افزایش یابد
- `crc32_combine` و `crc32c_combine` بر پایهٔ توان‌گیری سریع ماتریس GF(2) عمل می‌کنند و مجموع‌های بررسی بخش‌ها را در زمان لگاریتمی ادغام می‌کنند

## توضیحات رابط‌ها

### مجموع‌های بررسی شانزده‌بیتی

- `crc16_xmodem(data)` / `crc16_xmodem_ascii(text)`: به‌صورت یک‌باره CRC16-XMODEM را روی برش بایتی یا رشتهٔ صرفاً ASCII محاسبه می‌کند (مقدار اولیهٔ تمام‌صفر، مناسب هش‌کردن اسلات‌های خوشه)
- `crc16_ccitt(data)`: به‌صورت یک‌باره CRC16-CCITT-FALSE را محاسبه می‌کند
- `Crc16::xmodem()` / `Crc16::ccitt()`: محاسبه‌گر افزایشی ایجاد می‌کند و باید همراه با `update(chunk)`، `finalize()` و `reset()` استفاده شود

### مجموع‌های بررسی سی‌ودو بیتی

- `crc32(data)` / `crc32c(data)`: به‌صورت یک‌باره مجموع‌های بررسی IEEE 802.3 و Castagnoli را محاسبه می‌کند
- `Crc32::ieee()` / `Crc32::castagnoli()`: محاسبه‌گر افزایشی ایجاد می‌کند و باید همراه با `update(chunk)`، `finalize()` و `reset()` استفاده شود
- `crc32_combine(crc1, crc2, len2)` / `crc32c_combine(crc1, crc2, len2)`: دو مجموع‌های بررسی مجاور را به مجموع‌های بررسی دادهٔ الحاق‌شده تبدیل می‌کند

کد منبع و آزمایش‌ها را در [crc](https://github.com/anydb-run/api/tree/main/crc) ببینید.
