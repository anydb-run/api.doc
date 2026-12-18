# color/bench

Sada výkonových benchmarků pro převod barevných prostorů RGB/RGBA a YUV420, která měří propustnost kódování a dekódování [color](https://github.com/anydb-run/api/tree/main/color) a srovnává ji s nativní referenční implementací `libwebp` v jazyce C.

## Spuštění

Spusťte benchmark MoonBit v režimu Native nebo Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Přeložte a spusťte referenční program `libwebp` v jazyce C a provedte srovnávací benchmark MoonBit:

```bash
bun ./color/bench/script/run.js
```

Zobrazení náhledu nebo generování srovnávacího grafu SVG a spuštění profilování výkonu:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Testované položky

- `rgb_to_yuv_512`: Kódování RGB24 do YUV420 rovin při středním rozlišení (512×384)
- `rgba_to_yuv_1080p`: Kódování RGBA32 do YUV420 rovin v plném HD (1920×1080)
- `yuv_to_rgb_512`: Dekódování YUV420 do RGB24 při středním rozlišení (512×384)
- `yuv_to_rgba_1080p`: Dekódování YUV420 do RGBA32 v plném HD (1920×1080)
