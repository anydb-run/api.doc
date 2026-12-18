# color/bench

RGB/RGBA un YUV420 krāsu telpu pārveidošanas veiktspējas salīdzinājuma komplekts, kas mēra [color](https://github.com/anydb-run/api/tree/main/color) kodēšanas un atkodēšanas caurlaidi un salīdzina to ar `libwebp` C vietējo etalona implementāciju.

## Darbināšanas veids

Palaidiet MoonBit veiktspējas testus Native vai Wasm-GC režīmā:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilējiet un palaidiet `libwebp` C etalona programmu, pēc tam izpildiet MoonBit salīdzinājuma testus:

```bash
bun ./color/bench/script/run.js
```

Apskatiet vai ģenerējiet salīdzinājuma SVG diagrammas, kā arī palaidiet veiktspējas profilēšanu:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Novērtējamie testi

- `rgb_to_yuv_512`: RGB24 pārveidošana YUV420 plaknē vidējā izšķirtspējā (512×384)
- `rgba_to_yuv_1080p`: RGBA32 pārveidošana YUV420 plaknē pilnajā HD izšķirtspējā (1920×1080)
- `yuv_to_rgb_512`: YUV420 atjaunošana RGB24 formātā vidējā izšķirtspējā (512×384)
- `yuv_to_rgba_1080p`: YUV420 atjaunošana RGBA32 formātā pilnajā HD izšķirtspējā (1920×1080)
