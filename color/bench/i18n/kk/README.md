# color/bench

RGB/RGBA және YUV420 түс кеңістіктерін өзгерту өнімділігінің базалық сынақ жиынтығы, [color](https://github.com/anydb-run/api/tree/main/color) модулінің кодтау және декодтау өткізу қабілетін өлшеп, `libwebp` C нативті эталондық нұсқасымен салыстырады.

## Іске қосу тәсілі

MoonBit базалық сынақтарын Native немесе Wasm-GC режимінде іске қосу:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C эталондық бағдарламасын компиляциялап іске қосу және MoonBit салыстырмалы базалық сынағын орындау:

```bash
bun ./color/bench/script/run.js
```

Салыстырмалы SVG диаграмманы алдын ала қарау немесе жасау, сондай-ақ өнімділікті талдауды іске қосу:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Бағалау элементтері

- `rgb_to_yuv_512`: орташа ажыратымдылықтағы (512×384) RGB24 → YUV420 жазықтық кодтау
- `rgba_to_yuv_1080p`: толық HD (1920×1080) RGBA32 → YUV420 жазықтық кодтау
- `yuv_to_rgb_512`: орташа ажыратымдылықтағы (512×384) YUV420 → RGB24 қалпына келтіру
- `yuv_to_rgba_1080p`: толық HD (1920×1080) YUV420 → RGBA32 қалпына келтіру
