# color/bench

RGB/RGBA- en YUV420-kleurruimte-omsettingprestasie-benchmarkpakket, wat die kodeer- en dekodeer-deurset van [color](https://github.com/anydb-run/api/tree/main/color) meet en dit met die `libwebp`-C-inheemse verwysingsimplementasie vergelyk.

## Bedieningsmetode

Voer die MoonBit-benchmark onder Native of Wasm-GC uit:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompileer en voer die `libwebp`-C-verwysingsprogram uit, en voer dan die MoonBit-vergelykingsbenchmark uit:

```bash
bun ./color/bench/script/run.js
```

Bekyk of genereer die vergelykende SVG-grafiek, en voer ook prestasie-ontleding uit:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Evaluatoritems

- `rgb_to_yuv_512`: RGB24-na-YUV420-vlakkodeer by medium resolusie (512×384)
- `rgba_to_yuv_1080p`: RGBA32-na-YUV420-vlakkodeer by volle HD (1920×1080)
- `yuv_to_rgb_512`: YUV420-na-RGB24-herstel by medium resolusie (512×384)
- `yuv_to_rgba_1080p`: YUV420-na-RGBA32-herstel by volle HD (1920×1080)
