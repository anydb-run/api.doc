# color/bench

Ytelsesbenchmark-pakke for fargeromskonvertering mellom RGB/RGBA og YUV420, som måler kodings- og avkodningsgjennomstrømningen til [color](https://github.com/anydb-run/api/tree/main/color) og sammenligner den med den native C-referanseimplementasjonen `libwebp`.

## Slik kjører du den

Kjør MoonBit-benchmarken i Native eller Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompiler og kjør referanseprogrammet `libwebp` i C, og utfør MoonBit-sammenligningsbenchmarken:

```bash
bun ./color/bench/script/run.js
```

Forhåndsvis eller generer SVG-diagrammer for sammenligningen, og kjør en ytelsesprofilering:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Evalueringspunkter

- `rgb_to_yuv_512`: Planar RGB24-til-YUV420-koding, middels oppløsning (512×384)
- `rgba_to_yuv_1080p`: Planar RGBA32-til-YUV420-koding, full HD (1920×1080)
- `yuv_to_rgb_512`: Gjenoppretting av planar YUV420 til RGB24, middels oppløsning (512×384)
- `yuv_to_rgba_1080p`: Gjenoppretting av planar YUV420 til RGBA32, full HD (1920×1080)
