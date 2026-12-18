Berdasarkan Apple M2 Max (ARM64 / ARMv8 NEON) dan AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), bandingkan throughput `@color` dan C `libwebp` untuk konversi timbal balik RGB8 / RGBA8 dan YUV420 serta upsampling kromatik bilinear pada resolusi standar dan tinggi:

![Perbandingan throughput MoonBit color dan C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Konversi maju (`rgb_to_yuv_512` dan `rgba_to_yuv_1080p`): menggunakan pemuatan vektor berkelompok multi-piksel serta perkalian-penjumlahan matriks bilangan tetap integer; backend Native menggabungkan downsampling kromatik pada NEON dan AVX2
- Upsampling bilinear balik (`yuv_to_rgb_512` dan `yuv_to_rgba_1080p`): membandingkan jalur referensi `WebPPictureYUVAToARGB` dalam `libwebp`, dengan tetap menjaga konsistensi bit output BT.601
- Target Wasm-GC menggantikan pemotongan perkalian per-piksel dengan pencarian tabel LUT tanpa percabangan serta unrolling scanline, sehingga menyeimbangkan determinisme lintas platform dan kecepatan eksekusi
