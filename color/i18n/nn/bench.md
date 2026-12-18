Basert på Apple M2 Max (ARM64 / ARMv8 NEON) og AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), samanliknar vi gjennomstrøyminga til `@color` og C `libwebp` ved gjamsiddeleg konvertering mellom RGB8 / RGBA8 og YUV420 samt bilinear oppskalering av krominans, ved standard- og høgoppløysing:

![MoonBit color- og C libwebp-gjennomstrøymingssamanlikning](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Vidare konvertering (`rgb_to_yuv_512` og `rgba_to_yuv_1080p`): Brukar vektorlasting av fleire pikslar på éin gong og matrisemultiplikasjon og -addisjon med heiltalsfaste tal; Native-bakenden slår saman krominans-nedskaleringa under NEON og AVX2.
- Baklengs bilinear oppskalering (`yuv_to_rgb_512` og `yuv_to_rgba_1080p`): Samanliknar referansestien `WebPPictureYUVAToARGB` i `libwebp` og held bitkonsistensen i BT.601-utdataa.
- Wasm-GC-målet erstattar pikselvis multiplikasjon og avskjering med grenselause LUT-slag og utviding av skannelinjer, noko som ivaretar både plattformuavhengig determinisme og køyrefart.
