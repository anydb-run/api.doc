Sur Apple M2 Max (ARM64 / ARMv8 NEON) et AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), comparaison du débit de `@color` et de `libwebp` en C pour les conversions bidirectionnelles RGB8 / RGBA8 ↔ YUV420 et le suréchantillonnage bilinéaire de chrominance en résolution SD et HD :

![Comparaison du débit entre MoonBit color et libwebp en C](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversion directe (`rgb_to_yuv_512` et `rgba_to_yuv_1080p`) : chargement vectoriel groupé de plusieurs pixels et multiplication-accumulation matricielle en arithmique fixe entière ; le backend Native fusionne le sous-échantillonnage de chrominance sous NEON et AVX2
- Suréchantillonnage bilinéaire inverse (`yuv_to_rgb_512` et `yuv_to_rgba_1080p`) : comparaison avec le chemin de référence `WebPPictureYUVAToARGB` de `libwebp`, en préservant la cohérence bit-à-bit de la sortie BT.601
- La cible Wasm-GC remplace la multiplication et la troncature pixel par pixel par une recherche dans une LUT sans branche et un déroulage par ligne de balayage, conjuguant déterminisme interplateformes et vitesse d'exécution
