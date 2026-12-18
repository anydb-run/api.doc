# color/bench

Набір бенчмарків продуктивності перетворення між колірними просторами RGB/RGBA та YUV420, що вимірює пропускну здатність кодування та декодування [color](https://github.com/anydb-run/api/tree/main/color) і порівнює її з нативною реалізацією на C `libwebp`.

## Як запустити

Запустіть бенчмарк MoonBit у середовищі Native або Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Скомпілюйте й запустіть референтну C-програму `libwebp`, а потім виконайте порівняльний бенчмарк MoonBit:

```bash
bun ./color/bench/script/run.js
```

Перегляньте або згенеруйте порівняльну SVG-діаграму, а також запустіть аналіз продуктивності:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Тестові сценарії

- `rgb_to_yuv_512`: кодування RGB24 у YUV420 для середньої роздільної здатності (512×384)
- `rgba_to_yuv_1080p`: кодування RGBA32 у YUV420 для повної високої роздільної здатності (1920×1080)
- `yuv_to_rgb_512`: відновлення RGB24 із YUV420 для середньої роздільної здатності (512×384)
- `yuv_to_rgba_1080p`: відновлення RGBA32 із YUV420 для повної високої роздільної здатності (1920×1080)
