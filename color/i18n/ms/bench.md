Berdasarkan Apple M2 Max (ARM64 / ARMv8 NEON) dan AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), bandingkan daya pemprosesan `@color` dan C `libwebp` untuk penukaran dua hala antara RGB8 / RGBA8 dengan YUV420 serta pensampelan naik krominans dwilinear pada resolusi definisi standard dan tinggi:

![Perbandingan daya pemprosesan MoonBit color dan C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Penukaran hadapan (`rgb_to_yuv_512` dan `rgba_to_yuv_1080p`): menggunakan pemuatan vektor berkelompok berbilang piksel serta pendaraban-penambahan matriks nombor tetap integer; bakul Native menggabungkan pensampelan turun krominans di bawah NEON dan AVX2
- Pensampelan naik dwilinear songsang (`yuv_to_rgb_512` dan `yuv_to_rgba_1080p`): membandingkan laluan rujukan `WebPPictureYUVAToARGB` dalam `libwebp`, mengekalkan ketekalan bit output BT.601
- Sasaran Wasm-GC menggantikan pemotongan pendaraban piksel demi piksel dengan carian LUT sifar cabang dan pengembangan barisan imbasan, bagi mencapai keseimbangan antara kepastian rentas platform dan kelajuan pelaksanaan
