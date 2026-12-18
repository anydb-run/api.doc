# color/bench

کۆمەڵەی پێوەری ئەنجامی گۆڕینی بۆشایی ڕەنگی RGB/RGBA بۆ YUV420، کە هەڵمژینی کۆدکردن و کۆدشکاندنی [color](https://github.com/anydb-run/api/tree/main/color) پێوانە دەکات و بە جێبەجێکردنی سەرەتایی Cی `libwebp` بەراورد دەکرێت.

## شێوازی جێبەجێکردن

پێوەری MoonBit لە ژێر Native یان Wasm-GC جێبەجێ بکە:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

بەرنامەی سەرەتایی Cی `libwebp` کۆد و جێبەجێ بکە و پێوەری بەراوردی MoonBit بەڕێوە ببە:

```bash
bun ./color/bench/script/run.js
```

پێشبینین یان دروستکردنی هێڵکاری SVGی بەراوردی، هەروەها جێبەجێکردنی شیکاریی کارایی:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## بابەتەکانی هەڵسەنگاندن

- `rgb_to_yuv_512`：کۆدکردنی ڕووتی گۆڕینی RGB24 بۆ YUV420 لە ڕوونیی مامناوەند (512×384)
- `rgba_to_yuv_1080p`：کۆدکردنی ڕووتی گۆڕینی RGBA32 بۆ YUV420 لە ڕوونیی Full HD (1920×1080)
- `yuv_to_rgb_512`：گەڕاندنەوەی گۆڕینی YUV420 بۆ RGB24 لە ڕوونیی مامناوەند (512×384)
- `yuv_to_rgba_1080p`：گەڕاندنەوەی گۆڕینی YUV420 بۆ RGBA32 لە ڕوونیی Full HD (1920×1080)
