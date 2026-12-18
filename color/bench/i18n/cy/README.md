# color/bench

Set o fesul-droeon perfformiad ar gyfer trosglwyddo gofod lliw RGB/RGBA a YUV420, sy'n mesur trwythiant codio a dadgodio [color](https://github.com/anydb-run/api/tree/main/color), ac yn ei gymharu â gweithrediad cyfeiriadol C brodorol `libwebp`.

## Ffwd i redeg

Rhedeg fesul-droeon MoonBit dan Native neu Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Codi a rhedeg y rhaglen gyfeiriadol C `libwebp` ac yna gweithredu'r fesul-droon gymharol MoonBit:

```bash
bun ./color/bench/script/run.js
```

Rhagolwg neu gynhyrchu diagramau SVG cymharol, a rhedeg dadansoddiad perfformiad:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Eitemau asesu

- `rgb_to_yuv_512`: codio i fflat YUV420 o RGB24 ar gydraniad canolig (512×384)
- `rgba_to_yuv_1080p`: codio i fflat YUV420 o RGBA32 ar gydraniad HD llawn (1920×1080)
- `yuv_to_rgb_512`: adfer i RGB24 o YUV420 ar gydraniad canolig (512×384)
- `yuv_to_rgba_1080p`: adfer i RGBA32 o YUV420 ar gydraniad HD llawn (1920×1080)
