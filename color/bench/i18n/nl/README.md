# color/bench

Prestatiebenchmark-suite voor conversie tussen RGB/RGBA- en YUV420-kleurruimtes, die de coderings- en decoderingstoevoer van [color](https://github.com/anydb-run/api/tree/main/color) meet en vergelijkt met de native C-referentieimplementatie `libwebp`.

## Uitvoeringswijze

Voer de MoonBit-benchmark uit onder Native of Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Compileer en voer het C-referentieprogramma `libwebp` uit en voer de MoonBit-vergelijkingsbenchmark uit:

```bash
bun ./color/bench/script/run.js
```

Bekijk of genereer de vergelijkende SVG-grafiek en voer een prestatieanalyse uit:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Beoordeelde onderdelen

- `rgb_to_yuv_512`: Codering van RGB24 naar YUV420-vlakken bij gemiddelde resolutie (512×384)
- `rgba_to_yuv_1080p`: Codering van RGBA32 naar YUV420-vlakken bij full HD (1920×1080)
- `yuv_to_rgb_512`: Terugconversie van YUV420 naar RGB24 bij gemiddelde resolutie (512×384)
- `yuv_to_rgba_1080p`: Terugconversie van YUV420 naar RGBA32 bij full HD (1920×1080)
