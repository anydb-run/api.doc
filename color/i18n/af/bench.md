Op grond van Apple M2 Max (ARM64 / ARMv8 NEON) en AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), word die deurspoed van `@color` en C se `libwebp` vergelyk vir wederkerige omskakeling tussen RGB8 / RGBA8 en YUV420 asook bilineêre chroma-opmonstersneming by SD- en HD-oplossings:

![Vergelyking van deurspoed tussen MoonBit color en C se libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Voorwaartse omskakeling (`rgb_to_yuv_512` en `rgba_to_yuv_1080p`): Gebruik vektorlaaiings van meervoudige piksels in groepe en heelgetal-vaste-punt-matriksvermenigvuldigings en -optellings; die Native-agterkant kombineer chroma-ondermonstersneming onder NEON en AVX2
- Omgekeerde bilineêre opmonstersneming (`yuv_to_rgb_512` en `yuv_to_rgba_1080p`): Vergelyk die `WebPPictureYUVAToARGB`-verwysingspad in `libwebp`, terwyl BT.601-uitsetbitkonsekwentheid behou word
- Die Wasm-GC-doel vervang pikselgewyse vermenigvuldiging en afknip deur nulvertakkings-LUT-opslae en scanline-uitbreiding, en balanseer sodoende platvormoorspreekbare determinisme met uitvoeringstempo
