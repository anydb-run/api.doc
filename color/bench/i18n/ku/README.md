# color/bench

Kîtê benchmarkê performansa veguherandina valahiya rengê RGB/RGBA û YUV420, ku kapasîteya kodkirin û vekodkirina [color](https://github.com/anydb-run/api/tree/main/color) dipîve û bi referansa xwerû ya C `libwebp` re berawird dike.

## Awayê xebitandinê

Di bin Native an Wasm-GC de benchmarka MoonBit bixebitînin:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Bernameya referansê ya C `libwebp` kompile bikin û bixebitînin, paşê benchmarka berawirdkirinê ya MoonBit pêk bînin:

```bash
bun ./color/bench/script/run.js
```

Grafîka berawirdkirinê ya SVG pêşdîtin an çêkin, û profîlkirina performansê bixebitînin:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Pêwendiyên nirxandinê

- `rgb_to_yuv_512`: Kodkirina rasterast a RGB24 bo rûyê YUV420 di rezolûsyona navîn (512×384) de
- `rgba_to_yuv_1080p`: Kodkirina rasterast a RGBA32 bo rûyê YUV420 di rezolûsyona Full HD (1920×1080) de
- `yuv_to_rgb_512`: Vegerandina rûyê YUV420 bo RGB24 di rezolûsyona navîn (512×384) de
- `yuv_to_rgba_1080p`: Vegerandina rûyê YUV420 bo RGBA32 di rezolûsyona Full HD (1920×1080) de
