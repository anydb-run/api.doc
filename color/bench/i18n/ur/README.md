# color/bench

RGB/RGBA اور YUV420 کلر اسپیسز کے درمیان تبدیلی کی کارکردگی کا معیاری مجموعہ، جو [color](https://github.com/anydb-run/api/tree/main/color) کی انکوڈنگ اور ڈیکوڈنگ ٹھروٹ پٹ کے پیمائش کرتا ہے، اور `libwebp` کے C نیتیو حوالہ جاتی نفاذ سے موازنہ کرتا ہے۔

## چلانے کا طریقہ

MoonBit بینچ مارک کو Native یا Wasm-GC کے تحت چلائیں:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` کے C حوالہ جاتی پروگرام کو کمپائل کرکے چلائیں اور MoonBit کے تقابلی بینچ مارک کو انجام دیں:

```bash
bun ./color/bench/script/run.js
```

تقابلی SVG چارٹ کا پیش منظر دیکھیں یا تیار کریں، نیز کارکردگی کا تجزیہ چلائیں:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## جائزے کے پروجیکٹس

- `rgb_to_yuv_512`: درمیانے ریزولیوشن (512×384) کا RGB24 کو YUV420 پلینر انکوڈنگ میں تبدیل کرنا
- `rgba_to_yuv_1080p`: فل ایچ ڈی (1920×1080) کا RGBA32 کو YUV420 پلینر انکوڈنگ میں تبدیل کرنا
- `yuv_to_rgb_512`: درمیانے ریزولیوشن (512×384) کا YUV420 کو RGB24 میں بحال کرنا
- `yuv_to_rgba_1080p`: فل ایچ ڈی (1920×1080) کا YUV420 کو RGBA32 میں بحال کرنا
