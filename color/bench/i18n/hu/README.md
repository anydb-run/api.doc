# color/bench

RGB/RGBA és YUV420 színtér-átalakítási teljesítménybenchmark-csomag, amely a [color](https://github.com/anydb-run/api/tree/main/color) kódolási és dekódolási áteresztőképességét méri, majd összehasonlítja a `libwebp` natív C-es referenciamegvalósításával.

## Használat

Indítsa el a MoonBit-benchmarkot natív vagy Wasm-GC módban:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Fordítsa le és futtassa a `libwebp` C-es referenciaprogramot, majd hajtsa végre a MoonBit-összehasonlító benchmarkot:

```bash
bun ./color/bench/script/run.js
```

Tekintse meg vagy generálja az összehasonlító SVG-diagramot, valamint futtassa a teljesítményprofilozást:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Értékelt tesztek

- `rgb_to_yuv_512`：közepes felbontású (512×384) RGB24 → YUV420 síkbeli kódolás
- `rgba_to_yuv_1080p`：teljes HD-s (1920×1080) RGBA32 → YUV420 síkbeli kódolás
- `yuv_to_rgb_512`：közepes felbontású (512×384) YUV420 → RGB24 visszaalakítás
- `yuv_to_rgba_1080p`：teljes HD-s (1920×1080) YUV420 → RGBA32 visszaalakítás
