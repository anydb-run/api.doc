# color/bench

Sada benchmarkov výkonu konverzie farebných priestorov RGB/RGBA a YUV420, ktorá meria priepustnosť kódovania a dekódovania [color](https://github.com/anydb-run/api/tree/main/color) a porovnáva ju s natívnou referenčnou implementáciou `libwebp` v jazyku C.

## Spustenie

Spustite benchmark MoonBit v prostredí Native alebo Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilujte a spustite referenčný program `libwebp` v jazyku C a následne spustite porovnávací benchmark MoonBit:

```bash
bun ./color/bench/script/run.js
```

Zobrazte si alebo vygenerujte porovnávací diagram SVG a spustite profilovanie výkonu:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Hodnotené projekty

- `rgb_to_yuv_512`: Kódovanie RGB24 na YUV420 v strednom rozlíšení (512×384)
- `rgba_to_yuv_1080p`: Kódovanie RGBA32 na YUV420 v plnom rozlíšení HD (1920×1080)
- `yuv_to_rgb_512`: Rekonštrukcia YUV420 na RGB24 v strednom rozlíšení (512×384)
- `yuv_to_rgba_1080p`: Rekonštrukcia YUV420 na RGBA32 v plnom rozlíšení HD (1920×1080)
