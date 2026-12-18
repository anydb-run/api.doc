Basant-se en Apple M2 Max (ARM64 / ARMv8 NEON) i AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), es compara el rendiment de `@color` i C `libwebp` en la conversió mútua entre RGB8 / RGBA8 i YUV420, així com en el mostreig ascendent bilineal de la croma, a resolucions SD i HD:

![Comparativa del rendiment entre MoonBit color i C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversió directa (`rgb_to_yuv_512` i `rgba_to_yuv_1080p`): s'empra càrrega vectorial per grups de píxels i multiplicació-acumulació de matrius amb nombres fixos en format enter; el backend natiu combina el mostreig descendent de la croma sota NEON i AVX2
- Mostreig ascendent bilineal invers (`yuv_to_rgb_512` i `yuv_to_rgba_1080p`): es compara amb la ruta de referència `WebPPictureYUVAToARGB` de `libwebp`, mantenint la coherència de bits en la sortida BT.601
- L'objectiu Wasm-GC substitueix el retall per multiplicació píxel a píxel per una cerca en taula LUT sense bifurcacions i desplegada de línies d'escaneig, equilibrant el determinisme multiplataforma i la velocitat d'execució
