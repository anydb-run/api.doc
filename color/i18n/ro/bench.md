Pe baza Apple M2 Max (ARM64 / ARMv8 NEON) și AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), se compară debitul `@color` cu cel al `libwebp` din C pentru conversia reciprocă RGB8 / RGBA8 ↔ YUV420 și eșantionarea superioară biliniară a cromaticii, la rezoluții SD și HD:

![Comparația debitului între MoonBit color și C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversie directă (`rgb_to_yuv_512` și `rgba_to_yuv_1080p`): se utilizează încărcarea vectorială a mai multor pixeli în grupuri și operații de înmulțire-adunare matriceală cu numere fixe întregi; backend-ul Native combină eșantionarea inferioară a cromaticii sub NEON și AVX2
- Eșantionare superioară biliniară inversă (`yuv_to_rgb_512` și `yuv_to_rgba_1080p`): se compară cu calea de referință `WebPPictureYUVAToARGB` din `libwebp`, menținând coerența biților de ieșire BT.601
- Ținta Wasm-GC înlocuiește multiplicarea și decuparea pixel cu pixel prin căutări în LUT fără ramificații și prin desfășurarea scanliniilor, echilibrând determinismul multiplatformă cu viteza de execuție
