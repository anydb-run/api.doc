# color/bench

Rangkaian benchmark kinerja konversi ruang warna RGB/RGBA dan YUV420, mengukur throughput pengodean dan penguraian [color](https://github.com/anydb-run/api/tree/main/color), lalu membandingkannya dengan implementasi referensi asli C `libwebp`.

## Cara menjalankan

Jalankan benchmark MoonBit di lingkungan Native atau Wasm-GC:

```bash
moon run --release --target native color/bench
moon run --release --target wasm-gc color/bench
```

Kompilasi dan jalankan program referensi C `libwebp`, lalu jalankan benchmark perbandingan MoonBit:

```bash
bun ./color/bench/script/run.js
```

Lihat pratinjau atau hasilkan diagram SVG perbandingan, serta jalankan profiling kinerja:

```bash
bun ./color/bench/script/render.js --preview /tmp/svg_preview
./tool/prof.js color/bench
./tool/wat.js color/bench
```

## Item evaluasi

- `rgb_to_yuv_512`: pengodean planar RGB24 ke YUV420 pada resolusi menengah (512×384)
- `rgba_to_yuv_1080p`: pengodean planar RGBA32 ke YUV420 pada resolusi full HD (1920×1080)
- `yuv_to_rgb_512`: dekoding YUV420 ke RGB24 pada resolusi menengah (512×384)
- `yuv_to_rgba_1080p`: dekoding YUV420 ke RGBA32 pada resolusi full HD (1920×1080)
