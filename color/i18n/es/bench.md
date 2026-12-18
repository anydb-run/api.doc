Basado en Apple M2 Max（ARM64 / ARMv8 NEON）y AMD Ryzen AI Max+ 395（x86_64 / AVX2 + AVX-512）, se compara el rendimiento de `@color` y la biblioteca C `libwebp` en la conversión mutua entre RGB8 / RGBA8 y YUV420, así como en el sobremuestreo cromático bilineal, a resoluciones SD y HD:

![Comparación del rendimiento de MoonBit color y C libwebp](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversión directa（`rgb_to_yuv_512` y `rgba_to_yuv_1080p`）: se emplea carga vectorial de grupos de múltiples píxeles y multiplicación-acumulación matricial con enteros de punto fijo; el backend nativo fusiona el submuestreo cromático bajo NEON y AVX2.
- Sobremuestreo bilineal inverso（`yuv_to_rgb_512` y `yuv_to_rgba_1080p`）: se compara con la ruta de referencia `WebPPictureYUVAToARGB` en `libwebp`, manteniendo la consistencia de bits de salida según BT.601.
- El objetivo Wasm-GC sustituye el recorte por multiplicación píxel a píxel mediante tablas de consulta LUT sin bifurcaciones y desarrollo por línea de escaneo, equilibrando el determinismo multiplataforma y la velocidad de ejecución.
