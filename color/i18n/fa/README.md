# color

کتابخانهٔ تبدیل فضای رنگی BT.601 و افزایش نمونه‌برداری کروما دوطرفه‌خطی برای کدگذاری و رمزگشایی تصویر؛ بسته به بک‌اند، به‌ترتیب ARMv8 NEON و x86_64 AVX2 / AVX-512 (توزیع در زمان اجرای Native)، Wasm SIMD128 و جست‌وجوی جدول LUT بدون شاخه (Wasm-GC / JS) فعال می‌شود؛ خروجی بیت‌به‌بیت تمام اهداف یکسان است.

شامل تبدیل RGB8 / RGBA8 به YUV420 هم‌تراز با بلوک‌های مکرو (`rgb_to_yuv420`، `rgba_to_yuv420`)، افزایش نمونه‌برداری کروما دوطرفه‌خطی کل فریم و ردیف‌به‌ردیف برای بازگرداندن RGB8 / RGBA8 از YUV420 (`yuv420_to_rgb`، `yuv420_to_rgba`، `yuv420_fancy_row_to_rgb`، `yuv420_fancy_row_to_rgba`)، و ابزارهای برش اشباع و محاسبهٔ روشنایی.

## مثال استفاده

در `moon.pkg` وارد کنید:

```moonbit
import {
  "anydb/api/color",
}
```

تصویر RGB8 را به صفحهٔ YUV420 کدگذاری کنید، سپس با افزایش نمونه‌برداری به RGBA8 بازگردانید:

```moonbit
// آماده‌سازی ورودی RGB8 و صفحه‌های خروجی Y/U/V
let w = 64
let h = 48
let src = FixedArray::make(w * h * 3, b'\x80')
let y_plane = FixedArray::make(h * w, b'\x00')
let u_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')
let v_plane = FixedArray::make((h / 2) * (w / 2), b'\x00')

// تبدیل RGB8 و پرکردن صفحه‌های YUV420
@color.rgb_to_yuv420(src, w * 3, w, h, y_plane, w, u_plane, v_plane, w / 2)

// بازگرداندن پیکسل‌های RGBA8 با افزایش نمونه‌برداری کروما دوطرفه‌خطی (آلفا با 0xFF پر می‌شود)
let rgba = FixedArray::make(w * h * 4, b'\x00')
@color.yuv420_to_rgba(y_plane, w, u_plane, v_plane, w / 2, rgba, w * 4, w, h)
```

## توضیحات رابط

- `clamp_byte(v)` / `rgb_to_y(r, g, b)`: برش اشباع صحیح به بازهٔ `[0, 255]` و محاسبهٔ روشنایی تک‌پیکسلی BT.601 با دامنهٔ استودیویی
- `rgb_to_yuv420(...)` / `rgba_to_yuv420(...)`: تبدیل RGB8 / RGBA8 فشرده یا با گام به صفحه‌های Y/U/V با پرکردن لبه‌های بلوک‌های مکرو
- `yuv420_to_rgb(...)` / `yuv420_to_rgba(...)`: افزایش نمونه‌برداری کروما دوطرفه‌خطی کل فریم YUV420 و تبدیل به RGB8 / RGBA8
- `yuv420_fancy_row_to_rgb(...)` / `yuv420_fancy_row_to_rgba(...)`: بازگرداندن RGB8 / RGBA8 به‌صورت جریان‌ای ردیف‌به‌ردیف با استفاده از زمینهٔ کرومای ردیف‌های بالا و پایین

## ارزیابی عملکرد

${ ./bench.md }

کد منبع ارزیابی و اسکریپت‌های رسم در [color/bench](https://github.com/anydb-run/api/tree/main/color/bench) قابل مشاهده است.
