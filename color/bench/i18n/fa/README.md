# color/bench

مجموعهٔ معیارهای عملکردی تبدیل فضای رنگی RGB/RGBA به YUV420؛ اندازه‌گیری توان رمزگذاری و رمزگشایی [color](https://github.com/anydb-run/api/tree/main/color) و مقایسه با پیاده‌سازی مرجع بومی C در `libwebp`.

## نحوهٔ اجرا

اجرای معیارهای MoonBit در محیط Native یا Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

کامپایل و اجرای برنامهٔ مرجع Cِ `libwebp` و سپس اجرای معیار مقایسه‌ای MoonBit:

```bash
bun ./color/bench/script/run.js
```

پیش‌نمایش یا تولید نمودارهای مقایسه‌ای SVG و همچنین اجرای تحلیل عملکرد:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## موارد ارزیابی

- `rgb_to_yuv_512`: رمزگذاری تبدیل RGB24 به YUV420 پلنار با رزولوشن متوسط (512×384)
- `rgba_to_yuv_1080p`: رمزگذاری تبدیل RGBA32 به YUV420 پلنار با رزولوشن فول‌اچ‌دی (1920×1080)
- `yuv_to_rgb_512`: بازسازی RGB24 از YUV420 پلنار با رزولوشن متوسط (512×384)
- `yuv_to_rgba_1080p`: بازسازی RGBA32 از YUV420 پلنار با رزولوشن فول‌اچ‌دی (1920×1080)
