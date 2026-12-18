# color/bench

RGB/RGBA ir YUV420 spalvų erdvių konvertavimo našumo testavimo rinkinys, matuojantis [color](https://github.com/anydb-run/api/tree/main/color) kodavimo ir dekodavimo pralaidumą bei lyginantis su `libwebp` natyviu C etaloniniu įgyvendinimu.

## Paleidimo būdas

Paleiskite „MoonBit" našumo testus Native arba Wasm-GC aplinkoje:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Sukompiliuokite ir paleiskite `libwebp` C etaloninę programą bei atlikite „MoonBit" palyginamąjį našumo testą:

```bash
bun ./color/bench/script/run.js
```

Peržiūrėkite arba sugeneruokite palyginamąją SVG diagramą ir paleiskite našumo analizę:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Vertinami testai

- `rgb_to_yuv_512`： vidutinės raiškos (512×384) RGB24 konvertavimas į YUV420 plokštuminį kodavimą
- `rgba_to_yuv_1080p`： visos HD raiškos (1920×1080) RGBA32 konvertavimas į YUV420 plokštuminį kodavimą
- `yuv_to_rgb_512`： vidutinės raiškos (512×384) YUV420 atkūrimas į RGB24
- `yuv_to_rgba_1080p`： visos HD raiškos (1920×1080) YUV420 atkūrimas į RGBA32
