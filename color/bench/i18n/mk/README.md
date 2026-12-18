# color/bench

Сет за перформанс-тестирање на претворање меѓу RGB/RGBA и YUV420 цветови простори, што го мери протокот на кодирање и декодирање на [color](https://github.com/anydb-run/api/tree/main/color) и го споредува со нативната C-реализација на `libwebp`.

## Начин на извршување

Извршете ги MoonBit перформанс-тестовите во Native или Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Компилирајте и извршете ја референтната C-програма на `libwebp`, а потоа извршете ги споредбените MoonBit перформанс-тестови:

```bash
bun ./color/bench/script/run.js
```

Прегледајте или генерирајте споредбена SVG-графика, како и извршете перформанс-профилерирање:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Тестирани ставки

- `rgb_to_yuv_512`: кодирање RGB24 во YUV420 рамнина со средна резолуција (512×384)
- `rgba_to_yuv_1080p`: кодирање RGBA32 во YUV420 рамнина со Full HD резолуција (1920×1080)
- `yuv_to_rgb_512`: враќање од YUV420 во RGB24 со средна резолуција (512×384)
- `yuv_to_rgba_1080p`: враќање од YUV420 во RGBA32 со Full HD резолуција (1920×1080)
