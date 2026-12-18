# color/bench

RGB/RGBA va YUV420 rang fazolarini o‘zaro aylantirish unumdorligi mezon to‘plami, [color](https://github.com/anydb-run/api/tree/main/color) modulining kodlash va dekodlash o‘tkazish qobiliyatini o‘lchaydi hamda `libwebp` C tili asosidagi asl implementatsiya bilan taqqoslaydi.

## Ishga tushirish tartibi

MoonBit mezon testlarini Native yoki Wasm-GC muhitida ishga tushiring:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C tili asosidagi namuna dasturni kompilyatsiya qilib ishga tushiring va MoonBit taqqoslovchi mezon testlarini bajaring:

```bash
bun ./color/bench/script/run.js
```

Taqqoslovchi SVG diagrammalarni oldindan ko‘ring yoki yarating, shuningdek unumdorlik profillashini bajaring:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Baholash turlari

- `rgb_to_yuv_512`: o‘rtacha aniqlikdagi (512×384) RGB24 ni YUV420 tekislik kodiga o‘tkazish
- `rgba_to_yuv_1080p`: to‘liq yuqori aniqlikdagi (1920×1080) RGBA32 ni YUV420 tekislik kodiga o‘tkazish
- `yuv_to_rgb_512`: o‘rtacha aniqlikdagi (512×384) YUV420 ni RGB24 ga qaytarish
- `yuv_to_rgba_1080p`: to‘liq yuqori aniqlikdagi (1920×1080) YUV420 ni RGBA32 ga qaytarish
