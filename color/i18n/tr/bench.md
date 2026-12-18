Apple M2 Max (ARM64 / ARMv8 NEON) ve AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) üzerinde, `@color` ile C `libwebp`'in standart ve yüksek çözünürlüklerde RGB8 / RGBA8 ↔ YUV420 dönüşümü ve çift doğrusal kromatik üst örneklemeye yönelik aktarım hızı karşılaştırması:

![MoonBit color ile C libwebp aktarım hızı karşılaştırması](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- İleri dönüşüm (`rgb_to_yuv_512` ve `rgba_to_yuv_1080p`): Gruplu çok piksel vektör yükleme ve tamsayı sabit noktalı matris çarpım-toplama kullanılır; Native arka ucu NEON ve AVX2 altında kromatik alt örneklemeyi birleştirir
- Ters çift doğrusal üst örnekleme (`yuv_to_rgb_512` ve `yuv_to_rgba_1080p`): `libwebp`'deki `WebPPictureYUVAToARGB` referans yoluyla karşılaştırılır; BT.601 çıktı bit tutarlılığı korunur
- Wasm-GC hedefi, piksel bazlı çarpım-kırpma yerine sıfır dallanmalı LUT araması ve tarama satırı açılımıyla hem platformlar arası determinizmi hem de yürütme hızını dengeler
