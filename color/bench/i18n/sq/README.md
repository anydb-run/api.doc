# color/bench

Suitë testimesh për performancën e konvertimit të hapësirave ngjyrash RGB/RGBA dhe YUV420, që mat përpjerrshmërinë e kodimit dhe dekodimit të [color](https://github.com/anydb-run/api/tree/main/color) dhe e krahason me implementimin referues nativ C `libwebp`.

## Mënyrat e ekzekutimit

Ekzekutoni benchmark-un e MoonBit në Native ose Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompiloni dhe ekzekutoni programin referues C `libwebp` dhe kryeni benchmark-un krahasues të MoonBit:

```bash
bun ./color/bench/script/run.js
```

Shikoni përpara ose gjeneroni grafikun krahasues SVG, si dhe ekzekutoni analizën e performancës:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Vendet e testimit

- `rgb_to_yuv_512`: Kodim i planit YUV420 nga RGB24 me rezolucion mesatar (512×384)
- `rgba_to_yuv_1080p`: Kodim i planit YUV420 nga RGBA32 me rezolucion Full HD (1920×1080)
- `yuv_to_rgb_512`: Rikthim në RGB24 nga YUV420 me rezolucion mesatar (512×384)
- `yuv_to_rgba_1080p`: Rikthim në RGBA32 nga YUV420 me rezolucion Full HD (1920×1080)
