# icode/bench

مجموعهٔ آزمون‌های معیاری سریال‌سازی MoonBit، که عملکرد و حجم `icode`، `moonbitlang/protobuf` و کتابخانهٔ استاندارد `@json` را بر روی یک مجموعهٔ دادهٔ یکسان مقایسه می‌کند.

## مجموعه‌داده‌های آزمون

- `log`: ۱۰ هزار رکورد لاگ ساخت‌یافتهٔ دسترسی
- `mesh`: شبکهٔ ۲۵ هزار رأس مثلث سه‌بعدی
- `minecraft_savedata`: ۵۰۰ فایل ذخیرهٔ بازیکن با تو‌در‌تویی عمیق
- `mk48`: ۱ هزار فریم به‌روزرسانی بلادرنگ موجودیت‌ها و زمین

## اجرای ارزیابی

اجرای آزمون‌های معیاری release، جداگانه در Native و Wasm-GC:

```bash
moon run --release --target native icode/bench
moon run --release --target wasm-gc icode/bench
```

اجرای تمام اعتبارسنجی‌های رفت‌وبرگشتی رمزگذاری و رمزگشایی و آزمون‌های دودزنی `@bench`:

```bash
moon test --target native icode/bench
moon test --target wasm-gc icode/bench
```

## تحلیل عملکرد و تولید نمودارها

جمع‌آوری نمونه‌های داغ از Native Time Profiler (در macOS با `xctrace`):

```bash
moon run --release --target native --profile icode/bench
```

صادرات کد میان‌متنی Wasm-GC به‌شکل WAT برای تحلیل درون‌خطی‌سازی و بررسی‌های مرزی:

```bash
moon build --release --target wasm-gc --output-wat icode/bench
```

پیش‌نمایش محلی یا آپلود نمودار مقایسه‌ای SVG سه کتابخانه و به‌روزرسانی مستندات ارزیابی:

```bash
./icode/bench/script/render.js --preview /tmp/svg_preview
./icode/bench/script/render.js
```
