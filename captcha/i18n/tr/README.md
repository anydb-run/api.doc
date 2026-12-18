# captcha

Akış ışığı parçacıklı tıklama tabanlı doğrulama kodu oluşturma ve doğrulama kütüphanesi; Native, Wasm, Wasm-GC ve JS hedeflerini aynı anda destekler.

Meydan okuma görseli dinamik bir WebP animasyonu olarak işlenir; içeride kayıplı animasyon kodlamasını [webp](https://github.com/anydb-run/api/tree/main/webp) kütüphanesine devreder ve [blake3](https://github.com/anydb-run/api/tree/main/blake3) deterministik anahtar türetimi ile WyRand sözde rastgele akışını kullanarak durum bilgisi gerektirmeyen isabet alanlarının Rust uygulamasındaki koordinatlarla birebir tutarlı olmasını garanti eder.

## Kullanım örnekleri

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/captcha",
}
```

Doğrulama kodunu oluşturun, etkileşimli ipuçlarını işleyin ve kullanıcı tıklamalarını asenkron olarak kalıcı hale getirip doğrulayın:

```moonbit
// Girdi/çıktı gerektirmeyen saf fonksiyon yöntemi (asenkron depolamayı ana sistemin kendisinin yönettiği senaryolar için uygundur)
let cfg = @captcha.Config::default()
let challenge = @captcha.create_challenge(cfg, salt, seed)
// Ana sistem depolamaya asenkron olarak yazar, doğrulama sırasında seed'i atomik olarak siler ve ardından tıklama koordinatlarını karşılaştırır
@captcha.verify_clicks(cfg, salt, seed, clicks)

// Asenkron Store yöntemi (arka plan depolamasına bağlanmak için coroutine duraklatmayı destekler)
let store = @captcha.MemStore()
let cap = @captcha.Captcha(store, salt, config=cfg)

// Meydan okumayı oluşturun ve store'a asenkron olarak yazın (ttl_s~ saniyelik sona erme süresiyle)
let ch = cap.create_with_seed(seed)
// ch.rounds[0].tips sıralı SVG ipucu grafiklerini, ch.rounds[0].webp dinamik WebP bayt akışını temsil eder

// Doğrulama sırasında atomik del(seed) tüketimi tetiklenir ve doğrulamadan sonra seed iptal edilir
cap.verify(seed, clicks)
let _ = (challenge, ch)
```

İsabet alanını türetmek veya tek tur bir meydan okuma oluşturmak için bağımsız fonksiyonları kullanın:

```moonbit
// Sadece doğrulama noktalarını türetir, görsel işleme yapmaz
let target_list = @captcha.targets(cfg, salt, seed, cfg.round_count)

// Belirli bir turun etkileşimli grafiklerini ve dinamik WebP'sini bağımsız olarak işler
let single_round = @captcha.generate_round(cfg, salt, seed, 0)
let hit = target_list[0].contains(clicks[0].x, clicks[0].y)
let _ = (single_round, hit)
```

## Arayüz açıklaması

### Asenkron depolama sözleşmesi

- `Store`: Coroutine tabanlı asenkron, tek seferlik meydan okuma durumu depolama arayüzü; `async fn put(Self, Bytes, ttl_s~ : Int32)` (seed'i ve saniye cinsinden sona erme süresini yazar) ile `async fn del(Self, Bytes) -> Bool` (seed'i atomik olarak siler ve seed'in geçerli olup olmadığını döndürür) içerir
- `MemStore(max_entries?, now_ms?)`: Bellek eşlemeli `Store` referans uygulaması; maksimum öğe sınırı ve özel saat geri çağırma desteği sunar

### Oluşturma ve doğrulama giriş noktaları

- `Config` / `Config::default()`: Tuval genişliği ve yüksekliği, kodlama kalitesi, sona erme süresi, tur sayısı ve isabet toleransını yapılandırır
- `create_challenge(cfg, salt, seed)`: Girdi/çıktı gerektirmeyen saf fonksiyon; tüm turları içeren bir `Challenge` oluşturur
- `verify_clicks(cfg, salt, seed, clicks)`: Girdi/çıktı gerektirmeyen saf fonksiyon; ek bellek tahsisi yapmadan tıklama koordinatlarını ve dairesel isabet durumunu doğrular
- `Captcha(store, salt, config?)`: Dağıtım tuz değeri `salt`'ı, isteğe bağlı `Config` yapılandırmasını ve depolama arka planını bağlayarak parametreleri doğrular
- `Captcha::create_with_seed(seed)`: Asenkron olarak bir `Challenge` oluşturur ve `put(seed, ttl_s~)` aracılığıyla `store`'a yazar
- `Captcha::verify(seed, clicks)`: Atomik `del(seed)` tüketme çağrısını tetikler ve tıklama koordinatlarını doğrular
- `targets(cfg, salt, seed, round_count)` / `Target::contains(x, y)`: Deterministik yerleşim algoritmasına göre tüm `Target` nesnelerini (merkez ve isabet yarıçapı) döndürür ve bir koordinatın isabet edip etmediğini belirler
- `generate_round(cfg, salt, seed, round_idx)`: Tek bir `Round` görselini ve SVG ipucunu bağımsız olarak işler

### Sabitler ve hatalar

- `SALT_LEN`, `SEED_LEN`, `DEFAULT_TTL_S`, `DEFAULT_MAX_SEEDS`, `MAX_ROUND`: Tuz değeri, seed, varsayılan geçerlilik süresi, varsayılan maksimum önbelleklenen seed sayısı ve maksimum tur sayısı sınırlamaları
- `CaptchaError`: `InvalidConfig`, `InvalidRound`, `InvalidLength`, `VerifyFail`, `Expired`, `WebpEncode`, `StoreError(String)` hatalarını içerir ve `message()` metodunu sağlar

## Mimarî tasarım

- Deterministik kriptografik türetme: [blake3](https://github.com/anydb-run/api/tree/main/blake3) kütüphanesinin `hash_uint64_block` fonksiyonuyla skaler register'lar içinde sıfır bellek tahsisiyle seed türetir ve `WyRand` ile arka planlar arası isabet koordinatlarının tutarlılığını garanti eder
- Gökyüzü arka planı ve parçacık toplu işleme: Parçacık dağılımı için yapısal dizi kullanılarak sinüs ve kosinüs faz bileşenleri önceden hesaplanır. Native arka planı, C/SIMD uzantıları aracılığıyla ARM64 NEON ve x86_64 AVX2 için gökyüzü çizimi ile dallanmasız ışık lekesi karışımını hızlandırır; diğer arka planlar skaler veya SWAR yollarını çalıştırır ve sarmalayıcı kutulara göre görünmeyen alanları ayıklar.

## Performans değerlendirmesi

${ ./bench.md }

Referans programı ve zamanlama analizi yapılandırması [captcha/bench](https://github.com/anydb-run/api/tree/main/captcha/bench) dizininde yer almaktadır.
