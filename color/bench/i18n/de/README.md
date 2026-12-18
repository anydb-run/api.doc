# color/bench

Benchmark-Suite für die Leistungsfähigkeit der Farbraumumwandlung zwischen RGB/RGBA und YUV420; misst den Kodierungs- und Dekodierungsdurchsatz von [color](https://github.com/anydb-run/api/tree/main/color) und vergleicht ihn mit der nativen C-Referenzimplementierung von `libwebp`.

## Ausführung

MoonBit-Benchmark unter Native oder Wasm-GC ausführen:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp`-C-Referenzprogramm kompilieren und ausführen sowie den MoonBit-Vergleichsbenchmark starten:

```bash
bun ./color/bench/script/run.js
```

Vergleichendes SVG-Diagramm anzeigen oder generieren sowie Leistungsanalyse durchführen:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Bewertete Tests

- `rgb_to_yuv_512`: Kodierung von RGB24 in YUV420-Planarebene bei mittlerer Auflösung (512×384)
- `rgba_to_yuv_1080p`: Kodierung von RGBA32 in YUV420-Planarebene in Full HD (1920×1080)
- `yuv_to_rgb_512`: Umwandlung von YUV420 zurück in RGB24 bei mittlerer Auflösung (512×384)
- `yuv_to_rgba_1080p`: Umwandlung von YUV420 zurück in RGBA32 in Full HD (1920×1080)
