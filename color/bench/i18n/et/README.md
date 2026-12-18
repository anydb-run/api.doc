# color/bench

RGB/RGBA ja YUV420 värviruumide teisendamise jõudluse võrdluskomplekt, mis mõõdab [color](https://github.com/anydb-run/api/tree/main/color) kodeerimise ja dekodeerimise läbilaskevõimet ning võrdleb seda `libwebp` C loomuliku võrdlusimplementatsiooniga.

## Käivitamine

MoonBiti võrdluskatse käivitamine Native’i või Wasm-GC keskkonnas:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompileerige ja käivitage `libwebp` C võrdlusprogramm ning käivitage MoonBiti võrdluskatse:

```bash
bun ./color/bench/script/run.js
```

Võrdleva SVG-diagrammi eelvaade või genereerimine ning jõudlusprofiilimise käivitamine:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Hindamisüksused

- `rgb_to_yuv_512`: keskmise eraldusvõimega (512×384) RGB24 teisendamine YUV420 tasapinnaliseks kodeerimiseks
- `rgba_to_yuv_1080p`: täis-HD (1920×1080) RGBA32 teisendamine YUV420 tasapinnaliseks kodeerimiseks
- `yuv_to_rgb_512`: keskmise eraldusvõimega (512×384) YUV420 taastamine RGB24-ks
- `yuv_to_rgba_1080p`: täis-HD (1920×1080) YUV420 taastamine RGBA32-ks
