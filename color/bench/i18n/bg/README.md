# color/bench

Комплект за бенчмарк на производителността при преобразуване между цветовите пространства RGB/RGBA и YUV420, който измерва пропускателната способност при кодиране и декодиране на [color](https://github.com/anydb-run/api/tree/main/color) и я сравнява с нативната C реализация на `libwebp`.

## Начин на изпълнение

Изпълнете бенчмарка на MoonBit в среда Native или Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Компилирайте и изпълнете референтната C програма на `libwebp`, след което стартирайте сравнителния бенчмарк на MoonBit:

```bash
bun ./color/bench/script/run.js
```

Прегледайте или генерирайте сравнителна SVG диаграма и изпълнете профилиране на производителността:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Тествани сценарии

- `rgb_to_yuv_512`: кодиране на RGB24 с умерена резолюция (512×384) в планарно YUV420
- `rgba_to_yuv_1080p`: кодиране на RGBA32 с пълна висока дефиниция (1920×1080) в планарно YUV420
- `yuv_to_rgb_512`: възстановяване на RGB24 от YUV420 с умерена резолюция (512×384)
- `yuv_to_rgba_1080p`: възстановяване на RGBA32 от YUV420 с пълна висока дефиниция (1920×1080)
