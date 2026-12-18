# demo/app

Hedefler arası tam yığın örnek uygulamasının temel yönlendirme paketidir; Native ve Cloudflare Workers ortamlarında çalışır.

Kod üretecinin oluşturduğu `/todo` ve `/probe` RPC servislerini, sağlık kontrolü uç noktası `/health`'i, tıklama doğrulama kodu, cihaz çerezi, istek gövdesi sınırlama, CORS, gerçek IP çözümleme ve bağlantı günlüğü ara katmanlarını bir araya getirir.

Örnek arayüz tanımları [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ve [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) dizinlerinde, üretilen kod [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) dizinindedir.

## Kullanım örneği

`moon.pkg` dosyasına dahil edin:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Yönlendirme hizmetini oluşturun ve ana HTTP sunucusuna bağlayın:

```moonbit
// Varsayılan bellek tabanlı doğrulama kodu deposunu kullanarak hizmet örneğini oluşturun
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Veya özel doğrulama kodu deposunu açıkça aktarın (ör. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Sağlık kontrolü, doğrulama kodu, toplu RPC, akışlı gönderim ve tespit arayüzünü doğrulamak için uçtan uca entegrasyon testini çalıştırın:

```bash
moon test demo/app
```

## Arayüz açıklamaları

- `DEFAULT_BODY_LIMIT`: Varsayılan istek gövdesi bayt sınırı; 1 MiB olarak sabittir
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Bellek tabanlı doğrulama kodu deposunu kullanarak tam bir `@srv.Service` oluşturur; geçerli uzunlukta bir tuz değeri sağlanmazsa otomatik rastgele üretir
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` arayüzünü uygulayan herhangi bir depolama arka ucu ile yönlendirme hizmetini oluşturur; sırasıyla sağlık kontrolü, üretilen RPC yönlendirmeleri ile `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` ara katmanlarını bağlar
- `reset_demo_state()`: Örnek uygulamanın bellek tabanlı yapılacaklar listesi depolama durumunu sıfırlar (test izolasyonu için)
