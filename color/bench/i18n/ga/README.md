# color/bench

Sraith bhunlíne d'éifeachtúlacht aistrithe spásanna datha RGB/RGBA agus YUV420, a thomhaiseann táirgiúlacht chódúcháin agus dhíchódúcháin [color](https://github.com/anydb-run/api/tree/main/color), i gcomparáid leis an gcur i bhfeidhm tagartha dúchasach C `libwebp`.

## Modhanna rite

Rith bunlíne MoonBit faoi Native nó Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Códáil agus rith an clár tagartha C `libwebp`, ansin rith an bhunlíne chomparáide MoonBit:

```bash
bun ./color/bench/script/run.js
```

Réamhamharc nó gineadh cairt SVG chomparáide, agus rith anailís ar fheidhmíocht:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Táscairí measúnaithe

- `rgb_to_yuv_512`: códú plána YUV420 ó RGB24 ag taifeach meánach (512×384)
- `rgba_to_yuv_1080p`: códú plána YUV420 ó RGBA32 ag taifeach iomlán-HD (1920×1080)
- `yuv_to_rgb_512`: athchóiriú ó YUV420 go RGB24 ag taifeach meánach (512×384)
- `yuv_to_rgba_1080p`: athchóiriú ó YUV420 go RGBA32 ag taifeach iomlán-HD (1920×1080)
