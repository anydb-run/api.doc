# color/bench

Suite de referencia de rendimiento para la conversión entre espacios de color RGB/RGBA y YUV420, que mide el caudal de codificación y decodificación de [color](https://github.com/anydb-run/api/tree/main/color) y lo compara con la implementación de referencia nativa en C de `libwebp`.

## Modo de ejecución

Ejecutar las pruebas de referencia de MoonBit en modo Native o Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compilar y ejecutar el programa de referencia en C de `libwebp` y ejecutar las pruebas de referencia comparativas de MoonBit:

```bash
bun ./color/bench/script/run.js
```

Vista previa o generación de gráficos SVG comparativos, así como ejecución del análisis de rendimiento:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Elementos evaluados

- `rgb_to_yuv_512`: codificación de RGB24 a YUV420 en plano a resolución media (512×384)
- `rgba_to_yuv_1080p`: codificación de RGBA32 a YUV420 en plano a resolución Full HD (1920×1080)
- `yuv_to_rgb_512`: reconversión de YUV420 a RGB24 a resolución media (512×384)
- `yuv_to_rgba_1080p`: reconversión de YUV420 a RGBA32 a resolución Full HD (1920×1080)
