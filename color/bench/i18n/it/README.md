# color/bench

Kit di benchmark per le prestazioni di conversione tra gli spazi colore RGB/RGBA e YUV420, che misura il throughput di codifica e decodifica di [color](https://github.com/anydb-run/api/tree/main/color) e lo confronta con l'implementazione di riferimento nativa in C di `libwebp`.

## Modalità di esecuzione

Eseguire i benchmark di MoonBit in ambiente Native o Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compilare ed eseguire il programma di riferimento in C di `libwebp` e avviare il benchmark comparativo di MoonBit:

```bash
bun ./color/bench/script/run.js
```

Anteprima o generazione dei grafici SVG di confronto, nonché esecuzione dell'analisi delle prestazioni:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Progetti valutati

- `rgb_to_yuv_512`: codifica da RGB24 a piano YUV420 a risoluzione media (512×384)
- `rgba_to_yuv_1080p`: codifica da RGBA32 a piano YUV420 in Full HD (1920×1080)
- `yuv_to_rgb_512`: ricostruzione da YUV420 a RGB24 a risoluzione media (512×384)
- `yuv_to_rgba_1080p`: ricostruzione da YUV420 a RGBA32 in Full HD (1920×1080)
