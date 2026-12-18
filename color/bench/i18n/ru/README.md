# color/bench

Набор бенчмарков производительности для преобразования между цветовыми пространствами RGB/RGBA и YUV420. Измеряет пропускную способность кодирования и декодирования [color](https://github.com/anydb-run/api/tree/main/color) и сравнивает результаты с нативной эталонной реализацией `libwebp` на C.

## Способ запуска

Запуск бенчмарков MoonBit в среде Native или Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Компиляция и запуск эталонной программы `libwebp` на C, а также выполнение сравнительного бенчмарка MoonBit:

```bash
bun ./color/bench/script/run.js
```

Предпросмотр или генерация сравнительных SVG-диаграмм, а также запуск профилирования производительности:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Объекты тестирования

- `rgb_to_yuv_512`: кодирование RGB24 в плоское представление YUV420 при среднем разрешении (512×384)
- `rgba_to_yuv_1080p`: кодирование RGBA32 в плоское представление YUV420 в формате Full HD (1920×1080)
- `yuv_to_rgb_512`: восстановление RGB24 из YUV420 при среднем разрешении (512×384)
- `yuv_to_rgba_1080p`: восстановление RGBA32 из YUV420 в формате Full HD (1920×1080)
