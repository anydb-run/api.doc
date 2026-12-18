# color/bench

RGB/RGBA һәм YUV420 төс киңлекләрен үзара әверелдерү җитештерүчәнлек эталон тикшерү комплекты; ул [color](https://github.com/anydb-run/api/tree/main/color) модуленең кодлау һәм декодлау үткәрүчәнлеген үлчи һәм аны `libwebp`-ның C телендәге оригиналь референс реализациясе белән чагыштыра.

## Эшләтү ысулы

MoonBit эталон тикшерүен Native яки Wasm-GC шартларында эшләтегез:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C референс программасын компиляцияләп эшләтегез һәм MoonBit чагыштыру эталон тикшерүен үткәрегез:

```bash
bun ./color/bench/script/run.js
```

Чагыштыру SVG диаграммасын алдан карагыз яки булдырыгыз, шулай ук җитештерүчәнлек профилләүсен үткәрегез:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Бәяләү проектлары

- `rgb_to_yuv_512`: уртача ачыклыктагы (512×384) RGB24 форматын YUV420 яссылык форматына кодлау
- `rgba_to_yuv_1080p`: тулы югары ачыклыктагы (1920×1080) RGBA32 форматын YUV420 яссылык форматына кодлау
- `yuv_to_rgb_512`: уртача ачыклыктагы (512×384) YUV420 форматын RGB24 форматына торгызу
- `yuv_to_rgba_1080p`: тулы югары ачыклыктагы (1920×1080) YUV420 форматын RGBA32 форматына торгызу
