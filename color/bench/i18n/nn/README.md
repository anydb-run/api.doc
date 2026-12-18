# color/bench

Benchmarkpakke for ytse ved konvertering mellom fargeromma RGB/RGBA og YUV420, som måler koderings- og dekodegjennomsetjing for [color](https://github.com/anydb-run/api/tree/main/color) og samanliknar med den native C-referanseimplementasjonen `libwebp`.

## Korleis å køyre

Køyre MoonBit-benchmarken i Native eller Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilere og køyre referanseprogrammet `libwebp` i C og køyre MoonBit-samanlikningsbenchmarken:

```bash
bun ./color/bench/script/run.js
```

Førehandsvise eller generere SVG-diagram for samanlikninga, og køyre ytelsesprofilering:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Evalueringspunkt

- `rgb_to_yuv_512`: Kodering av RGB24 til YUV420-planar ved middels oppløysing (512×384)
- `rgba_to_yuv_1080p`: Kodering av RGBA32 til YUV420-planar ved full HD (1920×1080)
- `yuv_to_rgb_512`: Gjenoppretting av YUV420 til RGB24 ved middels oppløysing (512×384)
- `yuv_to_rgba_1080p`: Gjenoppretting av YUV420 til RGBA32 ved full HD (1920×1080)
