# color/bench

Сет за мерење перформанси при конверзији између RGB/RGBA и YUV420 простора боја, који мери пропусни опсег кодирања и декодирања [color](https://github.com/anydb-run/api/tree/main/color) и упоређује их са изворном C реализацијом `libwebp`.

## Начин покретања

Покрените MoonBit бенчмарк у окружењу Native или Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Компилирајте и покрените референтни C програм `libwebp`, а затим извршите MoonBit упоредни бенчмарк:

```bash
bun ./color/bench/script/run.js
```

Погледајте или генеришите SVG графикон упоређења, као и профил перформанси:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Процењене ставке

- `rgb_to_yuv_512`: кодирање RGB24 у YUV420 планарни формат средње резолуције (512×384)
- `rgba_to_yuv_1080p`: кодирање RGBA32 у YUV420 планарни формат у потпуној високој резолуцији (1920×1080)
- `yuv_to_rgb_512`: реконструкција YUV420 у RGB24 средње резолуције (512×384)
- `yuv_to_rgba_1080p`: реконструкција YUV420 у RGBA32 у потпуној високој резолуцији (1920×1080)
