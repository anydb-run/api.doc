# color/bench

Zestaw testów wydajności konwersji przestrzeni barw RGB/RGBA i YUV420, mierzący przepustowość kodowania i dekodowania [color](https://github.com/anydb-run/api/tree/main/color) oraz porównujący ją z natywną implementacją referencyjną `libwebp` w języku C.

## Sposób uruchamiania

Uruchom benchmarki MoonBit w środowisku Native lub Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Skompiluj i uruchom referencyjny program C `libwebp`, a następnie wykonaj porównawczy benchmark MoonBit:

```bash
bun ./color/bench/script/run.js
```

Podgląd lub generowanie porównawczych wykresów SVG oraz uruchomienie analizy wydajności:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Testowane zadania

- `rgb_to_yuv_512`: kodowanie RGB24 na płaszczyznę YUV420 przy średniej rozdzielczości (512×384)
- `rgba_to_yuv_1080p`: kodowanie RGBA32 na płaszczyznę YUV420 w rozdzielczości Full HD (1920×1080)
- `yuv_to_rgb_512`: odtwarzanie YUV420 do RGB24 przy średniej rozdzielczości (512×384)
- `yuv_to_rgba_1080p`: odtwarzanie YUV420 do RGBA32 w rozdzielczości Full HD (1920×1080)
