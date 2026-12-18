# hix/cookie

Durumsuz cihaz Cookie'si (varsayılan ad `i`) yayımlama, otomatik yenileme ve asenkron kullanıcı kimliği çıkarma middleware'si.

Her cihaz kimliği, 16 bayt kriptografik rastgele değer ve 3 bayt yayımlama günü birleştirilerek 26 karakterli base64url dizesi olarak kodlanır; ilk ziyarette `HttpOnly` uzun ömürlü Cookie otomatik olarak verilir, yenileme aralığına ulaşılınca otomatik yuvarlanarak yenilenir ve kullanıcı oturum kimliğinin ihtiyaç duyuldukça tembel yüklemesi desteklenir.

Alt alan adları arasında Cookie paylaşımı için Halka Açık Sonek Listesi'ne dayanarak kayıt edilebilir etki alanı (eTLD+1)'nın otomatik çıkarılmasına ihtiyaç duyulursa [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) ile birlikte kullanın.

## Kullanım Örneği

`moon.pkg` içinde içe aktarın:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Middleware'i yapılandırın ve RPC işleme fonksiyonunda cihaz ile kullanıcı kimliğini çıkarın:

```moonbit
// Kullanıcı kimliği sorgulama geri çağırması içeren middleware'i oluştur
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL dönmek ziyaretçiyi, sıfır dışı değer oturum açmış kullanıcı kimliğini belirtir
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC işleme fonksiyonunda ihtiyaç duyuldukça çıkar (aynı parti içinde sonuçlar otomatik önbelleğe alınır)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Arayüz Açıklaması

### Middleware ve Etki Alanı Adı Stratejisi

- `CookieI()`: Varsayılan cihaz Cookie middleware'ini oluşturur (ad `"i"`, yalnızca geçerli etki alanı adı, varsayılan 12 gün yenileme)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Asenkron kullanıcı kimliği çözümleme geri çağrısını oluşturur ve bağlar; ikincisi ek olarak `@srv.Request` kabul eder
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie adı, etki alanı adı stratejisi, `Secure` özniteliği ve `X-Forwarded-Host`'a güvenilip güvenilmeyeceğini yapılandırır
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Yenileme aralığını ve saat kaynağını ayarlar
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Mevcut bir örneğe asenkron kullanıcı kimliği çözümleyicisini ayarlar veya değiştirir
- `CookieI::wrap(next)`: `@srv.Layer`'ı uygular; cihaz kimliği ve sorgulama geri çağrısını istek özniteliklerine enjekte eder, ihtiyaç duyuldukça `Set-Cookie` yazar
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, sabit etki alanı adı veya özel çözümleme içeren `Domain` stratejisini tanımlar

### Kimlik Çıkarma ve Veri Tipleri

- `extract_device(ctx)`: Geçerli partinin `DeviceId`'sini çıkarır; middleware bağlı değilse geçici olarak yeni bir kimlik üretir
- `extract_guest_uid(ctx)`: Yapılandırılmış sorgulama geri çağrısını çağırarak `GuestUid`'yi çıkarır (oturum açılmamışsa `0`), `extract_uid` ile parti içi önbelleği paylaşır
- `extract_uid(ctx)`: Oturum açmış kullanıcının `Uid`'sini çıkarır; sorgu `0` dönerse `NeedSignin` durum hatası fırlatır
- `DeviceId`: `to_bytes()`, `to_base64()` (22 karakterli yönlendirme anahtarı), `is_new()` ve `is_renewed()` sağlar
- `Uid` / `GuestUid`: Kullanıcı kimliği sarmalayıcı tipleri; `val()` ile `UInt64` kimliği alınır
- `CookieError`: Yapılandırma doğrulama hatası; `BadDomain`, `BadName` ve `message()` içerir

### Kodlama ve Sabit Yardımcıları

- `b64url_encode(data)` / `b64url_decode(str)`: Dolgu olmadan base64url kodlama/çözme
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Etki alanı adı normalizasyonu ve sözdizimi doğrulama yardımcı fonksiyonları
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie varsayılan adı, varsayılan yenileme saniye sayısı, cihaz kimliği bayt uzunluğu ve geçerlilik süresi üst sınırı sabitleri
