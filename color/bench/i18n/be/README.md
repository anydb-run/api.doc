# color/bench

Набор эталонных тэстаў прадукцыйнасці пераўтварэння каляровых прастор RGB/RGBA і YUV420, які вымярае прапускную здольнасць кадавання і дэкадавання [color](https://github.com/anydb-run/api/tree/main/color) і параўноўвае яе з натывным C-рэферэнсам `libwebp`.

## Спосаб запуску

Запусціце эталонныя тэсты MoonBit у асяроддзі Native або Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Скампілюйце і запусціце C-рэферэнсную праграму `libwebp` і выканайце параўнальныя эталонныя тэсты MoonBit:

```bash
bun ./color/bench/script/run.js
```

Паглядзіце або згенеравайце параўнальныя SVG-дыяграмы, а таксама запусціце аналіз прадукцыйнасці:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Правераныя аперацыі

- `rgb_to_yuv_512`: кадаванне RGB24 у плоскім прадстаўленні YUV420 (сярэдняе разрозненне, 512×384)
- `rgba_to_yuv_1080p`: кадаванне RGBA32 у плоскім прадстаўленні YUV420 (поўнае высокае разрозненне, 1920×1080)
- `yuv_to_rgb_512`: аднаўленне RGB24 з плоскага прадстаўлення YUV420 (сярэдняе разрозненне, 512×384)
- `yuv_to_rgba_1080p`: аднаўленне RGBA32 з плоскага прадстаўлення YUV420 (поўнае высокае разрозненне, 1920×1080)
