# color/bench

RGB/RGBA və YUV420 rəng fəzaları arasında çevirmə performansının etalon dəsti; [color](https://github.com/anydb-run/api/tree/main/color) modulunun kodlaşdırma və dekodlaşdırma məhsuldarlığını ölçür, həmçinin `libwebp` C nativ istinad tətbiqi ilə müqayisə aparır.

## İşəsalma qaydası

Native və ya Wasm-GC rejimində MoonBit etalon testini işlədin:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C istinad proqramını kompilyasiya edib işlədin və MoonBit müqayisə etalon testini həyata keçirin:

```bash
bun ./color/bench/script/run.js
```

Müqayisə SVG diaqramına nəzər salın və ya onu yaradın, həmçinin performans profilləndirməsini işlədin:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Qiymətləndirmə layihələri

- `rgb_to_yuv_512`: orta ayırdetməli (512×384) RGB24-dən YUV420 planar kodlaşdırma
- `rgba_to_yuv_1080p`: tam yüksək ayırdetməli (1920×1080) RGBA32-dən YUV420 planar kodlaşdırma
- `yuv_to_rgb_512`: orta ayırdetməli (512×384) YUV420-dən RGB24-ə bərpa
- `yuv_to_rgba_1080p`: tam yüksək ayırdetməli (1920×1080) YUV420-dən RGBA32-ə bərpa
