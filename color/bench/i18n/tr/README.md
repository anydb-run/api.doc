# color/bench

RGB/RGBA ve YUV420 renk uzayı dönüşüm performansını kıyaslayan test paketi; [color](https://github.com/anydb-run/api/tree/main/color) modülünün kodlama ve kod çözme iş hacmini ölçer ve `libwebp` C yerel referans uygulamasıyla karşılaştırır.

## Çalıştırma

Native veya Wasm-GC altında MoonBit kıyaslamalarını çalıştırın:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

`libwebp` C referans programını derleyip çalıştırın ve MoonBit karşılaştırma testini yürütün:

```bash
bun ./color/bench/script/run.js
```

Karşılaştırmalı SVG grafiklerini önizleyin veya oluşturun, ayrıca performans analizini çalıştırın:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Değerlendirme Kalemleri

- `rgb_to_yuv_512`: Orta çözünürlükte (512×384) RGB24'ten YUV420 düzlemsel kodlamaya dönüşüm
- `rgba_to_yuv_1080p`: Tam HD'de (1920×1080) RGBA32'den YUV420 düzlemsel kodlamaya dönüşüm
- `yuv_to_rgb_512`: Orta çözünürlükte (512×384) YUV420'den RGB24'e geri dönüşüm
- `yuv_to_rgba_1080p`: Tam HD'de (1920×1080) YUV420'den RGBA32'ye geri dönüşüm
