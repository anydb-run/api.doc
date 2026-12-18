# color/bench

Kit penanda aras prestasi penukaran ruang warna RGB/RGBA dan YUV420, mengukur daya pemprosesan pengekodan dan penyahkodan [color](https://github.com/anydb-run/api/tree/main/color), serta membandingkannya dengan pelaksanaan rujukan asli C `libwebp`.

## Cara menjalankan

Jalankan penanda aras MoonBit dalam mod Native atau Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompil dan jalankan program rujukan C `libwebp`, kemudian laksanakan penanda aras perbandingan MoonBit:

```bash
bun ./color/bench/script/run.js
```

Pratonton atau jana carta SVG perbandingan, serta jalankan analisis prestasi:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Item penilaian

- `rgb_to_yuv_512`: Pengekodan planar RGB24 ke YUV420 pada resolusi sederhana (512×384)
- `rgba_to_yuv_1080p`: Pengekodan planar RGBA32 ke YUV420 pada resolusi definisi penuh (1920×1080)
- `yuv_to_rgb_512`: Pemulihan YUV420 ke RGB24 pada resolusi sederhana (512×384)
- `yuv_to_rgba_1080p`: Pemulihan YUV420 ke RGBA32 pada resolusi definisi penuh (1920×1080)
