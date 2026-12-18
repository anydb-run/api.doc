Surbaze de Apple M2 Max (ARM64 / ARMv8 NEON) kaj AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), komparu la trafluecon de `@color` kaj C `libwebp` por reciproka konverto inter RGB8 / RGBA8 kaj YUV420 kaj duobllineara kroma suprasamplado je normakura kaj altakura rezolucio:

![Komparo de trafluo inter MoonBit color kaj C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Antaŭenaj konvertoj (`rgb_to_yuv_512` kaj `rgba_to_yuv_1080p`): uzas vektoran ŝardon de pluraj pikseloj en grupoj kaj matrican multiplikadon-kun-aldono per interaj fiksaj-punktaj nombroj; la dorsvorto Native kunigas kroman malsuprasampladon sub NEON kaj AVX2
- Inversa duobllineara suprasamplado (`yuv_to_rgb_512` kaj `yuv_to_rgba_1080p`): kompare kun la referenca vojo `WebPPictureYUVAToARGB` en `libwebp`, konservante bitan konsiston de la eliro laŭ BT.601
- La Wasm-GC-celo anstataŭigas piksel-post-pikselan multiplikadon-kun-tranĝo per senbranĉa LUT-tabela konsultado kaj visklinia malkovrado, konservante ambaŭ plurplatforman determinacion kaj plenumrapidon
