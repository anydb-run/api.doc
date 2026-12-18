# color/bench

Benchmark-sæt til konvertering mellem farverummene RGB/RGBA og YUV420, der måler kodnings- og afkodningsgennemstrømningen for [color](https://github.com/anydb-run/api/tree/main/color) og sammenligner med `libwebp`'s native C-referenceimplementering.

## Sådan køres det

Kør MoonBit-benchmarken under Native eller Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilér og kør `libwebp`-referenceprogrammet i C, og udfør MoonBit-sammenligningsbenchmarken:

```bash
bun ./color/bench/script/run.js
```

Forhåndsgig eller generér sammenlignende SVG-diagrammer, samt kør en performanceprofilering:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Evaluerede projekter

- `rgb_to_yuv_512`: Kodning af RGB24 til YUV420-plan ved mellemhøj opløsning (512×384)
- `rgba_to_yuv_1080p`: Kodning af RGBA32 til YUV420-plan i fuld HD (1920×1080)
- `yuv_to_rgb_512`: Gengivelse af YUV420 til RGB24 ved mellemhøj opløsning (512×384)
- `yuv_to_rgba_1080p`: Gengivelse af YUV420 til RGBA32 i fuld HD (1920×1080)
