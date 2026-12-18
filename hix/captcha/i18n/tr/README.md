# hix/captcha

`hix` RPC sunucusu için tıklama doğrulama kodu ara katmanı ve hat protokolü kapsayıcısı.

HTTP yönlendirme ara katmanı bağlandıktan sonra `POST /captcha` soru dağıtımını otomatik olarak ele alır; RPC işleyici fonksiyonu `extract_captcha` çağırdığında toplu istek genişletilmiş yükünden kullanıcı tıklama koordinatlarını çözümleyerek alt katman doğrulamasını çalıştırır ve başarısızlık veya eksiklik durumunda otomatik olarak yeni soru ile `Captcha` durum çerçevesi dağıtır.

Alt katman parçacık doğrulama kodu motoru bkz. [captcha](https://github.com/anydb-run/api/tree/main/captcha), Valkey/Redis tabanlı durumsuz tohum deposu bkz. [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Kullanım örneği

`moon.pkg` içe aktarımı:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Doğrulama kodu ara katmanını bağlayın ve korumalı RPC uç noktalarında doğrulamayı çıkarın:

```moonbit
// Alt katman doğrulama kodu örneğini başlatın ve ara katmanını bağlayın (varsayılan olarak POST /captcha adresini dinler)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// İnsan-makine doğrulaması gerektiren RPC arayüzlerinin içinde çıkarıcıyı çağırın
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Arayüz açıklaması

### Ara katman ve çıkarıcı

- `DEFAULT_CAPTCHA_PATH`: Varsayılan meydan okuma oluşturma yönlendirme yolu `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: Tıklama cevabı genişletilmiş yükü için izin verilen maksimum bayt sayısı
- `CaptchaLayer(cap, path?)`: `@srv.Layer` uygulaması; `POST <path>` isteklerini yakalar, `icode` kodlu meydan okuma döndürür ve `Cache-Control: no-store` başlığını ayarlar, aynı zamanda alttaki RPC için doğrulama arka ucunu enjekte eder
- `Captcha()`: Doğrulama kodu geçiş işareti türü
- `extract_captcha(ctx)`: `ctx.captcha_answer()` üzerinden tıklama cevabını çözüp doğrular (aynı toplu işlemde yalnızca bir kez doğrulanır); eksiklik veya doğrulama hatasında yeni meydan okuma üretir ve kodlanmış yüke sahip `Status(Captcha, ...)` fırlatır

### Hat protokolü ve kodlama yardımcıları

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: Sabit uzunlukta 16 baytlık doğrulama kodu tohumu sarmalayıcı türü
- `WireKind` / `WireRound` / `WireChallenge`: Ön uçtaki `Captcha.hix` ile uyumlu meydan okuma hat protokolü yapıları; `icode_encode()` ve `icode_decode(bytes, limit?)` destekler
- `ClickAnswer`: Ön uç tarafından gönderilen cevap yapısı; `seed` ve `clicks` koordinat dizisini içerir
- `encode_challenge(ch)`: `@captcha.Challenge` yapısını `WireChallenge` formatına dönüştürür ve baytlara kodlar
- `decode_click_answer(bytes)`: İstemci cevabını çözer ve `(seed, Array[@captcha.Click])` döndürür
