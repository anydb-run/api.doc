# color/bench

Seti ya majaribio ya utendaji kwa kubadilisha nafasi za rangi RGB/RGBA na YUV420, inayopima kiwango cha uwekaji na uondoaji wa msimbo wa [color](https://github.com/anydb-run/api/tree/main/color), na kulinganisha na utekelezaji wa marejeo wa asili wa C wa `libwebp`.

## Jinsi ya kuendesha

Endesha majaribio ya MoonBit chini ya Native au Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Unda kisha uendeshe programu ya marejeo ya C ya `libwebp` na utekezeze majaribio ya kulinganisha ya MoonBit:

```bash
bun ./color/bench/script/run.js
```

Tazama mapema au unda mchoro wa SVG wa kulinganisha, na pia uendeshe uchanganuzi wa utendaji:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Vipimo vya tathmini

- `rgb_to_yuv_512`: Uwekaji wa msimbo wa kubadilisha RGB24 kuwa YUV420 katika tambarare kwa mwonekano wa wastani (512×384)
- `rgba_to_yuv_1080p`: Uwekaji wa msimbo wa kubadilisha RGBA32 kuwa YUV420 katika tambarare kwa mwonekano wa HD kamili (1920×1080)
- `yuv_to_rgb_512`: Urejeshaji wa kubadilisha YUV420 kuwa RGB24 kwa mwonekano wa wastani (512×384)
- `yuv_to_rgba_1080p`: Urejeshaji wa kubadilisha YUV420 kuwa RGBA32 kwa mwonekano wa HD kamili (1920×1080)
