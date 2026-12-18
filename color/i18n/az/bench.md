Apple M2 Max (ARM64 / ARMv8 NEON) və AMD Ryzen AI Max+ 395 (x86_64 / AVX2 + AVX-512) əsasında `@color` və C `libwebp` arasında standart və yüksək ayırdetmə həllərdə RGB8 / RGBA8 ilə YUV420 formatlarının qarşılıqlı çevrilməsi və xətti kromatik yuxarı nümunələmənin məhsuldarlığının müqayisəsi:

![MoonBit color və C libwebp məhsuldarlığının müqayisəsi](https://x-0.kdns.fr/C29Yv7WbbD5CjFrMyPGA8-MpBhhUuiyPuVMzXgIcGxQ)

- Müsbət çevirmə (`rgb_to_yuv_512` və `rgba_to_yuv_1080p`): bir neçə pikselin qrup şəklində vektorla yüklənməsi və tam ədədli sabit nöqtəli matris vurma-toplama əməliyyatlarından istifadə edilir; Native arxa ucu NEON və AVX2 altında kromatik aşağı nümunələməni birləşdirir
- Tərs xətti yuxarı nümunələmə (`yuv_to_rgb_512` və `yuv_to_rgba_1080p`): `libwebp`-dəki `WebPPictureYUVAToARGB` istinad yoluna qarşı müqayisə aparılır, BT.601 çıxış bit uyğunluğu qorunur
- Wasm-GC hədəfi piksel-piksel vurma və kəsmə əməliyyatlarını sıfır budaqlı LUT cədvəl axtarışı və sətir üzrə genişləndirmə ilə əvəz edərək platformalararası deterministikliyi və icra sürətini eyni anda təmin edir
