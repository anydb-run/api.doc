# color/bench

Testni komplet za usporedbu performansi pretvorbe između kolornih prostora RGB/RGBA i YUV420, koji mjeri propusnost kodiranja i dekodiranja [color](https://github.com/anydb-run/api/tree/main/color) te je uspoređuje s izvornom implementacijom `libwebp` napisanom u C-u.

## Način pokretanja

Pokretanje MoonBit benchmarka u Native ili Wasm-GC okruženju:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilacija i pokretanje referentnog programa `libwebp` u C-u te izvršavanje usporednih benchmark testova za MoonBit:

```bash
bun ./color/bench/script/run.js
```

Pregled ili generiranje usporednih SVG grafikona te pokretanje analize performansi:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Testirani elementi

- `rgb_to_yuv_512`: Kodiranje RGB24 u YUV420 ravninu, srednja rezolucija (512×384)
- `rgba_to_yuv_1080p`: Kodiranje RGBA32 u YUV420 ravninu, Full HD (1920×1080)
- `yuv_to_rgb_512`: Obnova RGB24 iz YUV420, srednja rezolucija (512×384)
- `yuv_to_rgba_1080p`: Obnova RGBA32 iz YUV420, Full HD (1920×1080)
