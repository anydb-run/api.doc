# color/bench

Suite de référence pour les performances de conversion entre les espaces colorimétriques RGB/RGBA et YUV420, mesurant le débit d'encodage et de décodage de [color](https://github.com/anydb-run/api/tree/main/color) et le comparant à l'implémentation de référence native en C `libwebp`.

## Mode d'exécution

Exécuter les benchmarks MoonBit en mode Native ou Wasm-GC :

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compiler et exécuter le programme de référence C `libwebp`, puis lancer le benchmark comparatif MoonBit :

```bash
bun ./color/bench/script/run.js
```

Apercevoir ou générer les diagrammes SVG comparatifs, ainsi que lancer l'analyse des performances :

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Projets évalués

- `rgb_to_yuv_512` : encodage de RGB24 en plan YUV420 à résolution moyenne (512×384)
- `rgba_to_yuv_1080p` : encodage de RGBA32 en plan YUV420 en Full HD (1920×1080)
- `yuv_to_rgb_512` : restitution de YUV420 en RGB24 à résolution moyenne (512×384)
- `yuv_to_rgba_1080p` : restitution de YUV420 en RGBA32 en Full HD (1920×1080)
