# color/bench

Kit benchmark coileanaidh airson tionndadh eadar spàsan-datha RGB/RGBA agus YUV420, a' tomhas reata còdachaidh is dì-chòdachaidh [color](https://github.com/anydb-run/api/tree/main/color), agus ga choimeas ri dearbhadh tùsail C `libwebp`.

## Dòigh obrachaidh

Ruithibh am benchmark MoonBit fo Native no Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Còdaichibh is ruithibh prògram dearbhaidh C `libwebp`, agus ruithibh benchmark coimeas MoonBit:

```bash
bun ./color/bench/script/run.js
```

Ro-shealladh no gineadh grafaichean SVG coimeas, agus ruithibh mion-sgrùdadh coileanaidh:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Pròiseactan measaidh

- `rgb_to_yuv_512`: còdachadh RGB24 gu YUV420 plèana aig rùn meadhanach (512×384)
- `rgba_to_yuv_1080p`: còdachadh RGBA32 gu YUV420 plèana aig làn-rùn (1920×1080)
- `yuv_to_rgb_512`: ath-nuadhachadh YUV420 gu RGB24 aig rùn meadhanach (512×384)
- `yuv_to_rgba_1080p`: ath-nuadhachadh YUV420 gu RGBA32 aig làn-rùn (1920×1080)
