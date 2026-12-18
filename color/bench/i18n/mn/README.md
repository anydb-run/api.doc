# color/bench

RGB/RGBA болон YUV420 өнгөний огторгуйн хувиргалтын гүйцэтгэлийн стандарт багц бөгөөд [color](https://github.com/anydb-run/api/tree/main/color)-ын кодчлол, тайлбарчлалын дамжуулах чадварыг хэмжиж, `libwebp`-ийн C хэл дээрх уугуул жишиг хэрэгжүүлэлттэй харьцуулна.

## Ажиллуулах арга

Native эсвэл Wasm-GC орчинд MoonBit гүйцэтгэлийн стандартаар хэмжих:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp`-ийн C хэл дээрх жишиг программыг компиляцилан ажиллуулж, MoonBit-ийн харьцуулалтын стандартаар хэмжих:

```bash
bun ./color/bench/script/run.js
```

Харьцуулалтын SVG диаграммыг урьдчилан харах эсвэл үүсгэх, мөн гүйцэтгэлийн шинжилгээ хийх:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Үнэлгээний төслүүд

- `rgb_to_yuv_512`：Дунд нягтралтай (512×384) RGB24-ээс YUV420 хавтгай кодчлох
- `rgba_to_yuv_1080p`：Бүрэн өндөр тод (1920×1080) RGBA32-аас YUV420 хавтгай кодчлох
- `yuv_to_rgb_512`：Дунд нягтралтай (512×384) YUV420-аас RGB24 тайлбарчлал
- `yuv_to_rgba_1080p`：Бүрэн өндөр тод (1920×1080) YUV420-аас RGBA32 тайлбарчлал
