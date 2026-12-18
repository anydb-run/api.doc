# color/bench

የRGB/RGBA እና YUV420 የቀለም ቦታዎችን መለዋዋጫ አፈጻጸም መደበኛ ሙከራ፤ የ[color](https://github.com/anydb-run/api/tree/main/color)ን የማስተካከልና የማግለጥ ፍጥነት የሚለካ ሲሆን፣ ከ`libwebp` C ተፈጥሯዊ ማጣቀሻ አፈጻጸም ጋር ይነጻጸራል።

## የሥራ ዘዴ

በNative ወይም Wasm-GC ሥር የMoonBitን መደበኛ ሙከራ ያስኬዱ፦

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C የማጣቀሻ ፕሮግራምን አዘጋጅተው አስኬድ፣ እንዲሁም የMoonBitን የማነጻጸሪያ መደበኛ ሙከራ አካሂድ፦

```bash
bun ./color/bench/script/run.js
```

የማነጻጸሪያ SVG ስእሎችን ይመልከቱ ወይም ይፈጥሩ፣ እንዲሁም የአፈጻጸም ትንተና ያካሂዱ፦

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## የግምገማ ፕሮጀክቶች

- `rgb_to_yuv_512`፦ በመካከለኛ ጥራት (512×384) RGB24 ወደ YUV420 ፕሌን ማስተካከያ
- `rgba_to_yuv_1080p`፦ ሙሉ HD (1920×1080) RGBA32 ወደ YUV420 ፕሌን ማስተካከያ
- `yuv_to_rgb_512`፦ በመካከለኛ ጥራት (512×384) YUV420 ወደ RGB24 ማስመለስ
- `yuv_to_rgba_1080p`፦ ሙሉ HD (1920×1080) YUV420 ወደ RGBA32 ማስመለስ
