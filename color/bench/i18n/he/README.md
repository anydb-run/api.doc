# color/bench

מערכת מבחני ביצועים להמרת מרחבי צבע RGB/RGBA ל-YUV420, המודדת את קצב עיבוד הקידוד והפיענוח של [color](https://github.com/anydb-run/api/tree/main/color), ומשווה אותו למימוש הייחוס הנייטיבי ב-C של `libwebp`.

## אופן ההפעלה

הרצת מבחני הביצועים של MoonBit בסביבת Native או Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

תרגול והרצת תוכנית הייחוס ב-C של `libwebp` וביצוע מבחן ההשוואה של MoonBit:

```bash
bun ./color/bench/script/run.js
```

תצוגה מקדימה או יצירת תרשימי SVG להשוואה, וכן הרצת ניתוח ביצועים:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## פריטי המדידה

- `rgb_to_yuv_512`: קידוד מ-RGB24 ל-YUV420 פלנרי ברזולוציה בינונית (512×384)
- `rgba_to_yuv_1080p`: קידוד מ-RGBA32 ל-YUV420 פלנרי ברזולוציית Full HD (1920×1080)
- `yuv_to_rgb_512`: שחזור מ-YUV420 ל-RGB24 ברזולוציה בינונית (512×384)
- `yuv_to_rgba_1080p`: שחזור מ-YUV420 ל-RGBA32 ברזולוציית Full HD (1920×1080)
