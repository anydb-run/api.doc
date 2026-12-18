# color/bench

Benchmarkaĵo por la rendimento de kolorspaca konvertado inter RGB/RGBA kaj YUV420, mezurante la kodan kaj malkodan trapasecon de [color](https://github.com/anydb-run/api/tree/main/color) kaj komparante ĝin kun la natura C-referenca efektivigo de `libwebp`.

## Maniero de ekzekuto

Ekzekutu la MoonBit-benchmarkon sub Native aŭ Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilu kaj ekzekutu la C-referencan programon de `libwebp`, kaj plenumu la komparan MoonBit-benchmarkon:

```bash
bun ./color/bench/script/run.js
```

Antaŭrigardu aŭ generu komparajn SVG-grafojn, kaj ekzekutu rendimentan analizadon:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Taksataj elementoj

- `rgb_to_yuv_512`: konvertado de RGB24 al YUV420-plana kodado je meza rezolucio (512×384)
- `rgba_to_yuv_1080p`: konvertado de RGBA32 al YUV420-plana kodado je plena alta difino (1920×1080)
- `yuv_to_rgb_512`: restarigo de YUV420 al RGB24 je meza rezolucio (512×384)
- `yuv_to_rgba_1080p`: restarigo de YUV420 al RGBA32 je plena alta difino (1920×1080)
