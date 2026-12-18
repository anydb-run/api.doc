# color/bench

RGB/RGBA- ja YUV420-väriavaruuksien muunnosten suorituskykytestisarja, joka mittaa [color](https://github.com/anydb-run/api/tree/main/color) -kirjaston koodaus- ja dekoodaustehokkuutta ja vertaa sitä `libwebp`-natiivireferenssiimplementaatioon.

## Käyttötapa

Suorita MoonBit-testisarja Native- tai Wasm-GC-ympäristössä:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Käännä ja aja `libwebp` C-referenssiohjelma sekä suorita MoonBit-vertailutesti:

```bash
bun ./color/bench/script/run.js
```

Esikatsele tai luo vertailu-SVG-kaavio sekä suorita suorituskykyanalyysi:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Testikohteet

- `rgb_to_yuv_512`: keskitarkkuuden (512×384) RGB24:n muuntaminen YUV420-planar-koodaukseksi
- `rgba_to_yuv_1080p`: täystarkkuuden (1920×1080) RGBA32:n muuntaminen YUV420-planar-koodaukseksi
- `yuv_to_rgb_512`: keskitarkkuuden (512×384) YUV420:n palauttaminen RGB24-muotoon
- `yuv_to_rgba_1080p`: täystarkkuuden (1920×1080) YUV420:n palauttaminen RGBA32-muotoon
