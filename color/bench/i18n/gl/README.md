# color/bench

Conxunto de probas de rendemento para a conversión entre espazos de cor RGB/RGBA e YUV420, que mide o rendemento de codificación e descodificación de [color](https://github.com/anydb-run/api/tree/main/color) e o compara coa implementación de referencia nativa en C de `libwebp`.

## Modo de execución

Executa as probas de MoonBit en Native ou Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compila e executa o programa de referencia en C de `libwebp` e executa as probas comparativas de MoonBit:

```bash
bun ./color/bench/script/run.js
```

Previsualiza ou xera gráficos SVG comparativos, así como executa o perfilado de rendemento:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Probas realizadas

- `rgb_to_yuv_512`: codificación de RGB24 a YUV420 planar a resolución media (512×384)
- `rgba_to_yuv_1080p`: codificación de RGBA32 a YUV420 planar a Full HD (1920×1080)
- `yuv_to_rgb_512`: reconstrución de YUV420 a RGB24 a resolución media (512×384)
- `yuv_to_rgba_1080p`: reconstrución de YUV420 a RGBA32 a Full HD (1920×1080)
