# color/bench

RGB/RGBA- og YUV420-litrarúmsbreytinga-árangursmælikvarðasuite; mælir kóðunar- og afkóðunargetu [color](https://github.com/anydb-run/api/tree/main/color) og ber saman við C-frumútgáfu `libwebp`.

## Hvernig er keyrt

Keyrðu MoonBit-árangursmælikvarðann undir Native eða Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Smíðaðu og keyrðu C-frumforrit `libwebp` og keyrðu MoonBit-samanburðarmælikvarðann:

```bash
bun ./color/bench/script/run.js
```

Forskoðaðu eða búðu til SVG-samanburðargraf og keyrðu afköstagreiningu:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Matsefni

- `rgb_to_yuv_512`: Miðlungsupplausn (512×384) RGB24 í YUV420-flötukóðun
- `rgba_to_yuv_1080p`: Full HD (1920×1080) RGBA32 í YUV420-flötukóðun
- `yuv_to_rgb_512`: Miðlungsupplausn (512×384) YUV420 aftur í RGB24
- `yuv_to_rgba_1080p`: Full HD (1920×1080) YUV420 aftur í RGBA32
