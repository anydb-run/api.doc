# color/bench

Маҷмӯи санҷишии иҷрои табдили фазои рангаи RGB/RGBA ва YUV420, ки ҳаҷми коркарди рамзгузорӣ ва рамзкушоии [color](https://github.com/anydb-run/api/tree/main/color)-ро чен карда, онро бо иҷрои аслии C-и `libwebp` муқоиса мекунад.

## Тарзи иҷро

Иҷрои санҷиши MoonBit дар муҳити Native ё Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Рамзгузорӣ ва иҷрои барномаи намунавии C-и `libwebp`, инчунин иҷрои санҷиши муқоисавии MoonBit:

```bash
bun ./color/bench/script/run.js
```

Пешнамоиш ё тавлиди диаграммаи SVG-и муқоисавӣ ва иҷрои таҳлили иҷро:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Бандҳои арзёбӣ

- `rgb_to_yuv_512`: рамзгузории табдили RGB24 ба YUV420-и ҳамвор дар тафкифи миёна (512×384)
- `rgba_to_yuv_1080p`: рамзгузории табдили RGBA32 ба YUV420-и ҳамвор дар тафкифи Full HD (1920×1080)
- `yuv_to_rgb_512`: барқарорсозии табдили YUV420 ба RGB24 дар тафкифи миёна (512×384)
- `yuv_to_rgba_1080p`: барқарорсозии табдили YUV420 ба RGBA32 дар тафкифи Full HD (1920×1080)
