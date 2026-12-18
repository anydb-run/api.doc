# color/bench

مجموعة اختبارات مرجعية لأداء تحويل فضاءات الألوان RGB/RGBA وYUV420، تقيس إنتاجية ترميز وفك ترميز [color](https://github.com/anydb-run/api/tree/main/color)، وتقارنها بالتنفيذ المرجعي الأصلي بلغة C لمكتبة `libwebp`.

## طريقة التشغيل

تشغيل اختبارات MoonBit المرجعية في بيئة Native أو Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

ترجمة وتشغيل البرنامج المرجعي `libwebp` بلغة C، ثم تنفيذ الاختبار المقارن لـ MoonBit:

```bash
bun ./color/bench/script/run.js
```

معاينة أو إنشاء مخططات SVG المقارنة، بالإضافة إلى تشغيل تحليل الأداء:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## بنود التقييم

- `rgb_to_yuv_512`: ترميز RGB24 إلى YUV420 مسطّح بدقة متوسطة (512×384)
- `rgba_to_yuv_1080p`: ترميز RGBA32 إلى YUV420 مسطّح بدقة Full HD (1920×1080)
- `yuv_to_rgb_512`: استعادة RGB24 من YUV420 بدقة متوسطة (512×384)
- `yuv_to_rgba_1080p`: استعادة RGBA32 من YUV420 بدقة Full HD (1920×1080)
