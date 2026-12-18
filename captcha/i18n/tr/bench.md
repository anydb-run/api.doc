Apple M2 Max (ARM64) ve AMD Ryzen AI Max+ 395 (x86_64) platformlarında, varsayılan tuval boyutunda `@captcha` (Yerel C/SIMD ve Wasm-GC) ile Rust [captcha_verify](https://atomgit.com/i18n-site/rs/tree/main/captcha_verify) modülünün oluşturma, işleme ve doğrulama iş verimliliği karşılaştırılıyor:

![MoonBit captcha ile Rust captcha_verify iş verimliliği karşılaştırması](https://x-0.kdns.fr/kIs6gUOcBecfRifXYU2uz_bHYFZgJwrQnS-xt6n3ego)

- Tam oluşturma sürecinde parçacık işleme ve dinamik WebP kodlama süreleri ayrı ayrı ölçülüyor; Yerel arka uçta yapı dizisi parçacık fazı, NEON / AVX2 gökyüzü aydınlatma çizimi ve dallanmasız ışık lekesi karışımı etkinleştiriliyor
- İpucu koordinat türetme (`targets`) ve tıklama doğrulama (`verify`) işlemleri yalnızca BLAKE3 ile WyRand durum hesaplamalarını içerir; piksel arabelleğinin kodlanması veya kodunun çözülmesi gerekmez
- Wasm-GC ve Yerel arka uç, aynı yapılandırma, tuz ve tohum değerleriyle her koordinatta birebir aynı isabet konumlarını üretir
