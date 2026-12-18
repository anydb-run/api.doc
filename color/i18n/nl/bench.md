Op basis van Apple M2 Max (ARM64 / ARMv8 NEON) en AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) wordt de doorvoer van `@color` en C `libwebp` vergeleken bij het onderling omzetten van RGB8 / RGBA8 en YUV420 in standaard- en hoge resoluties, inclusief bilineaire chroma-upsampling:

![Vergelijking van de doorvoer tussen MoonBit color en C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Voorwaartse conversie (`rgb_to_yuv_512` en `rgba_to_yuv_1080p`): gebruik van vectorladingen met meerdere pixels per groep en matrixvermenigvuldigingen met gehele fixed-point-getallen; de Native-backend combineert chroma-downsampling onder NEON en AVX2
- Omgekeerde bilineaire upsampling (`yuv_to_rgb_512` en `yuv_to_rgba_1080p`): vergelijking met het referentiepad `WebPPictureYUVAToARGB` in `libwebp`, waarbij de bitconsistentie van de BT.601-uitvoer wordt behouden
- Het Wasm-GC-doel vervangt pixelgewijze vermenigvuldiging en afkapping door een zero-branch LUT-opzoektafel en scanline-ontvouwing, waarmee zowel cross-platform-determinisme als uitvoeringssnelheid worden gewaarborgd
