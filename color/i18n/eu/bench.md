Apple M2 Max (ARM64 / ARMv8 NEON) eta AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) oinarri hartuta, `@color` eta C-ko `libwebp` konparatu SD eta HD bereizmenetan RGB8 / RGBA8 eta YUV420 elkar-bihurtzean eta kromagaitasunaren bilinear hazi-prozesuan bolumenarekin:

![MoonBit color eta C-ko libwebp-en bolumenaren konparazioa](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Bihurtze aurreratua (`rgb_to_yuv_512` eta `rgba_to_yuv_1080p`): pixel-multzoak taldeka kargatzea eta zenbaki-oso finkoetako matrizeen biderkatu-gehitu erabiltzen dira; Native atzealdeak kromagaitasunaren laginketa beherakoa NEON eta AVX2 bidez bateratzen du
- Kromagaitasunaren bihurtze bilinear alderantzikatua (`yuv_to_rgb_512` eta `yuv_to_rgba_1080p`): `libwebp`-ko `WebPPictureYUVAToARGB` erreferentzia-bidearekin konparatzen da, BT.601 irteerako biten koherentzia mantenduz
- Wasm-GC helburuak adarrik gabeko LUT taula-bilaketak eta lerro-eskenatzearen zabalkuntza erabiltzen ditu pixel bakoitzeko biderkadura-ebakidura ordezteko, plataforma anitzeko zehaztasuna eta exekuzio-abiadura bateratuz
