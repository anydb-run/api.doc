# captcha/bench

İşık parçacığı tabanlı tıklama CAPTCHA oluşturma, parçacık işleme, WebP animasyon kodlama ve tıklama doğrulama için uçtan uca performans kıyaslama seti.

Çekirdek kütüphane [captcha](https://github.com/anydb-run/api/tree/main/captcha) konumundadır; karşılaştırma metrikleri için çekirdek kütüphane belgelerindeki performans değerlendirme bölümüne bakın.

## Çalıştırma Yöntemleri

Native ve Wasm-GC uçtan uca kıyaslama testlerini çalıştırma:

```bash
./native.release.js captcha/bench
./wasm.gc.release.js captcha/bench
```

MoonBit ve Rust uçtan uca karşılaştırmalı kıyaslama testlerini çalıştırma ve sonuçları oluşturma:

```bash
bun ./captcha/bench/script/run.js
```

Yoğun kullanılan fonksiyonları analiz etmek için örnekleme ve ters derleme araçlarını kullanma:

```bash
./tool/prof.js captcha/bench
./tool/wat.js captcha/bench
```

## Değerlendirme Başlıkları

- Challenge tam oluşturma: Düzen planlaması, gökyüzü ışığı enterpolasyonu, parçacık işleme ve WebP animasyon kodlamayı kapsayan toplam süre
- Yalnızca parçacık işleme: `targets` düzeni ile kare başına parçacık ve arka plan kompozitleme sürelerinin ayrı istatistikleri
- Yalnızca hedef türetme: Saf BLAKE3 ve WyRand koordinat türetme sürelerinin değerlendirilmesi
- Tıklama doğrulaması: Depolama tüketimi ile dairesel alan isabet doğrulama sürelerinin değerlendirilmesi
