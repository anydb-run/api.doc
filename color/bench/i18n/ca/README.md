# color/bench

Kit de proves de rendiment per a la conversió entre espais de color RGB/RGBA i YUV420, que mesura el rendiment d’encodificació i decodificació de [color](https://github.com/anydb-run/api/tree/main/color) i el compara amb la implementació de referència nativa en C de `libwebp`.

## Com executar-lo

Executeu les proves de referència de MoonBit en entorn Native o Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compileu i executeu el programa de referència en C de `libwebp` i executeu les proves comparatives de MoonBit:

```bash
bun ./color/bench/script/run.js
```

Visualitzeu o genereu els gràfics SVG comparatius i executeu l’anàlisi de rendiment:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Proves incloses

- `rgb_to_yuv_512`: codificació de RGB24 a YUV420 en pla amb resolució mitjana (512×384)
- `rgba_to_yuv_1080p`: codificació de RGBA32 a YUV420 en pla amb resolució Full HD (1920×1080)
- `yuv_to_rgb_512`: reconversió de YUV420 a RGB24 amb resolució mitjana (512×384)
- `yuv_to_rgba_1080p`: reconversió de YUV420 a RGBA32 amb resolució Full HD (1920×1080)
