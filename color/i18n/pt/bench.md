Com base no Apple M2 Max (ARM64 / ARMv8 NEON) e no AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512), compara o throughput de conversão mútua entre RGB8 / RGBA8 e YUV420 e de sobreamostragem bilinear de crominância entre `@color` e a `libwebp` em C, em resoluções SD e HD:

![Comparação de throughput entre MoonBit color e libwebp em C](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Conversão direta (`rgb_to_yuv_512` e `rgba_to_yuv_1080p`): utiliza carregamento vetorial de múltiplos pixels em grupo e multiplicação-acumulação de matrizes com ponto fixo inteiro; o backend nativo combina a subamostragem de crominância sob NEON e AVX2
- Sobreamostragem bilinear reversa (`yuv_to_rgb_512` e `yuv_to_rgba_1080p`): compara com o caminho de referência `WebPPictureYUVAToARGB` da `libwebp`, mantendo a consistência de bits na saída BT.601
- O alvo Wasm-GC substitui a multiplicação e o recorte por pixel por consultas a LUTs sem ramificação e pela expansão de linhas de varredura, equilibrando determinismo multiplataforma e velocidade de execução
