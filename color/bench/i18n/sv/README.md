# color/bench

Prestandabenchmarkskit för konvertering mellan färgrymderna RGB/RGBA och YUV420, som mäter genomsättningshastigheten för kodning och avkodning av [color](https://github.com/anydb-run/api/tree/main/color) och jämför med den nativa `libwebp` C-referensimplementationen.

## Körning

Kör MoonBit-benchmarken i Native eller Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilera och kör `libwebp` C-referensprogrammet samt utför MoonBit-jämförelsebenchmarken:

```bash
bun ./color/bench/script/run.js
```

Förhandsgranska eller generera jämförande SVG-diagram samt kör prestandaprofilering:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Testobjekt

- `rgb_to_yuv_512`: Kodning av RGB24 till YUV420-plan vid medelupplösning (512×384)
- `rgba_to_yuv_1080p`: Kodning av RGBA32 till YUV420-plan i Full HD (1920×1080)
- `yuv_to_rgb_512`: Återställning av YUV420 till RGB24 vid medelupplösning (512×384)
- `yuv_to_rgba_1080p`: Återställning av YUV420 till RGBA32 i Full HD (1920×1080)
