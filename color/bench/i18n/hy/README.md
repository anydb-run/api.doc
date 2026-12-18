# color/bench

RGB/RGBA և YUV420 գունային տարածությունների փոխակերպման կատարողականության չափման հավաքածու․ չափում է [color](https://github.com/anydb-run/api/tree/main/color)-ի կոդավորման և ապակոդավորման անցունակությունը, համեմատում `libwebp` C լեզվի բնիկ հղման իրականացման հետ։

## Գործարկման եղանակ

Գործարկեք MoonBit-ի չափման թեստերը Native կամ Wasm-GC միջավայրում․

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Կոմպիլեք և գործարկեք `libwebp` C լեզվի հղման ծրագիրը, ապա կատարեք MoonBit-ի համեմատական չափման թեստերը․

```bash
bun ./color/bench/script/run.js
```

Դիտեք կամ ստեղծեք համեմատական SVG գծապատկերներ, ինչպես նաև գործարկեք կատարողականության վերլուծություն․

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Գնահատման նախագծեր

- `rgb_to_yuv_512`․ միջին լուծաչափով (512×384) RGB24-ից դեպի YUV420 հարթ կոդավորում
- `rgba_to_yuv_1080p`․ լրիվ սահուն պատկերի (1920×1080) RGBA32-ից դեպի YUV420 հարթ կոդավորում
- `yuv_to_rgb_512`․ միջին լուծաչափով (512×384) YUV420-ից դեպի RGB24 վերականգնում
- `yuv_to_rgba_1080p`․ լրիվ սահուն պատկերի (1920×1080) YUV420-ից դեպի RGBA32 վերականգնում
