# color/bench

RGB/RGBA eta YUV420 kolore-espazioen arteko bihurketen errendimendu-neurgailu multzoa; [color](https://github.com/anydb-run/api/tree/main/color) ataleko kodetze- eta deskodetze-zabalkuntza neurtzen du, `libwebp` C jatorrizko erreferentzia-inplementazioarekin alderatuz.

## Nola exekutatu

Exekutatu MoonBit neurgailuak Native edo Wasm-GC ingurunean:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Konpilatu eta exekutatu `libwebp` C erreferentzia-programa, eta abiarazi MoonBit alderaketa-neurgailua:

```bash
bun ./color/bench/script/run.js
```

Aurrebista edo sortu alderaketa-SVG grafikoa, eta abiarazi errendimendu-analisia:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Neurtzeko errutinak

- `rgb_to_yuv_512`: erresoluzio ertainean (512×384) RGB24 formatutik YUV420 plano-kodetzea
- `rgba_to_yuv_1080p`: Full HD (1920×1080) RGBA32 formatutik YUV420 plano-kodetzea
- `yuv_to_rgb_512`: erresoluzio ertainean (512×384) YUV420 formatutik RGB24 formatura berreskuratzea
- `yuv_to_rgba_1080p`: Full HD (1920×1080) YUV420 formatutik RGBA32 formatura berreskuratzea
