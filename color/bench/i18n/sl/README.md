# color/bench

Referenčni komplet za merjenje zmogljivosti pretvorbe barvnih prostorov RGB/RGBA in YUV420, ki meri pretok kodiranja in dekodiranja [color](https://github.com/anydb-run/api/tree/main/color) ter ga primerja z izvorno implementacijo `libwebp` v C.

## Način izvajanja

Zaženite MoonBitov referenčni test v okolju Native ali Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Prevedite in zaženite referenčni program `libwebp` v C ter izvedite MoonBitov primerjalni referenčni test:

```bash
bun ./color/bench/script/run.js
```

Predogledajte ali ustvarite primerjalni diagram SVG ter izvedite profiliranje zmogljivosti:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Merjeni projekti

- `rgb_to_yuv_512`: kodiranje RGB24 v YUV420 v ravnini pri srednji ločljivosti (512×384)
- `rgba_to_yuv_1080p`: kodiranje RGBA32 v YUV420 v ravnini pri polni visoki ločljivosti (1920×1080)
- `yuv_to_rgb_512`: obnovitev RGB24 iz YUV420 pri srednji ločljivosti (512×384)
- `yuv_to_rgba_1080p`: obnovitev RGBA32 iz YUV420 pri polni visoki ločljivosti (1920×1080)
