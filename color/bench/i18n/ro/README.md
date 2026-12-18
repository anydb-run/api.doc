# color/bench

Set de teste de referință pentru performanța conversiei spațiilor de culoare RGB/RGBA și YUV420, care măsoară debitul de codare și decodare al [color](https://github.com/anydb-run/api/tree/main/color) și îl compară cu implementarea de referință nativă în C `libwebp`.

## Mod de rulare

Rulați testele de referință MoonBit în mediu Native sau Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compilați și rulați programul de referință C `libwebp`, apoi executați testul comparativ MoonBit:

```bash
bun ./color/bench/script/run.js
```

Previzualizați sau generați diagrame SVG comparative și rulați analiza performanței:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Proiecte evaluate

- `rgb_to_yuv_512`: codare planară de la RGB24 la YUV420 la rezoluție medie (512×384)
- `rgba_to_yuv_1080p`: codare planară de la RGBA32 la YUV420 la rezoluție Full HD (1920×1080)
- `yuv_to_rgb_512`: reconstrucție de la YUV420 la RGB24 la rezoluție medie (512×384)
- `yuv_to_rgba_1080p`: reconstrucție de la YUV420 la RGBA32 la rezoluție Full HD (1920×1080)
