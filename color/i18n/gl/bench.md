Baseándose no Apple M2 Max (ARM64 / ARMv8 NEON) e no AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), compárase o rendemento de `@color` fronte a `libwebp` en C na conversión mutua entre RGB8 / RGBA8 e YUV420 e na sobremostraxe bilinear de crominancia a resolución estándar e alta:

![Comparación do rendemento entre MoonBit color e C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversión directa (`rgb_to_yuv_512` e `rgba_to_yuv_1080p`): emprégase a carga vectorial por grupos de píxeles e a multiplicación-acumulación matricial con números enteiros de punto fixo; o backend nativo combina a submostraxe de crominancia baixo NEON e AVX2
- Sobremostraxe bilinear inversa (`yuv_to_rgb_512` e `yuv_to_rgba_1080p`): compárase coa ruta de referencia `WebPPictureYUVAToARGB` en `libwebp`, mantendo a consistencia dos bits de saída BT.601
- O obxectivo Wasm-GC substitúe o recorte por multiplicación píxel a píxel por consultas a táboas LUT sen ramificacións e a expansión por liñas de escaneo, equilibrando o determinismo multiplataforma e a velocidade de execución
