# hix/cookie

Vəziyyətsiz cihazlar üçün Cookie-nin (varsayılan adı `i`) verilməsi, avtomatik yenilənməsi və istifadəçi şəxsiyyətinin asinkron çıxarılması üzrə vasitəçi proqram.

Hər bir cihaz identifikatoru 16 bayt kriptoqrafik təsadüfi məlumat və 3 bayt verilmə müddəti kodundan ibarət 26 simvolluq base64url stringidir. İlk giriş zamanı avtomatik olaraq `HttpOnly` xüsusiyyətinə malik uzunmüddətli Cookie verilir; yeniləmə intervalı çatdıqda isə avtomatik yenilənir. Eyni zamanda istifadəçi sessiya ID-sinin tələb üzrə gecikdirilmiş yükləməsi dəstəklənir.

Ümumi sufix siyahısına əsasən qeydiyyat oluna bilən eTLD+1 domenini avtomatik çıxararaq Cookie-ləri alt domenlər arasında paylaşmaq üçün [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) modulundan istifadə edin.

## İstifadə nümunəsi

`moon.pkg` faylına daxil edin:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Vasitəçi proqramı konfiqurasiya edin və RPC emal funksiyasında cihaz və istifadəçi şəxsiyyətini çıxarın:

```moonbit
// İstifadəçi şəxsiyyətinin sorğulanması geri çağırması ilə vasitəçi proqram qurun
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL qaytarılması qonaq olduğunu, sıfırdan fərqli qiymət isə daxil olmuş istifadəçi ID-sini göstərir
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC emal funksiyasında tələb olunduğu halda çıxarın (eyni partiyada nəticələr avtomatik keşlənir)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Arayüz izahı

### Vasitəçi proqram və domen siyasəti

- `CookieI()`: Varsayılan cihaz Cookie vasitəçi proqramını yaradır (adı `"i"`, yalnız cari domen, varsayılan 12 günlük yeniləmə müddəti)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Asinkron istifadəçi şəxsiyyətinin təhlil edilməsi geri çağırmasını yaradır və bağlayır; sonuncu ayrıca `@srv.Request` qəbul edir
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie adını, domen siyasətini, `Secure` xüsusiyyətini və `X-Forwarded-Host` başlığının etibarlı sayılıb-sayılmayacağını konfiqurasiya edir
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Yeniləmə intervalını və saat mənbəyini təyin edir
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Mövcud nümunə üçün asinkron istifadəçi şəxsiyyəti təhlilçisini təyin edir və ya əvəz edir
- `CookieI::wrap(next)`: `@srv.Layer` interfeysini həyata keçirir, cihaz identifikatorunu və sorğu geri çağırmasını sorğu xüsusiyyətlərinə daxil edir, həmçinin tələb olunduqda `Set-Cookie` başlığını yazır
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, sabit domen və ya xüsusi təhlilə əsaslanan `Domain` siyasətlərini müəyyən edir

### Şəxsiyyətin çıxarılması və məlumat tipləri

- `extract_device(ctx)`: Cari partiyadan `DeviceId`-ni çıxarır; vasitəçi proqram bağlanmamışdırsa, müvəqqəti olaraq yeni identifikator yaradır
- `extract_guest_uid(ctx)`: Konfiqurasiya edilmiş sorğu geri çağırmasını çağıraraq `GuestUid`-ni çıxarır (daxil olmamış istifadəçi üçün `0`), nəticəni `extract_uid` ilə partiya daxilində paylaşır
- `extract_uid(ctx)`: Daxil olmuş istifadəçinin `Uid`-ini çıxarır; sorğu `0` qaytararsa, `NeedSignin` və
- `DeviceId`：`to_bytes()`, `to_base64()` (22 simvol marşrut açarı), `is_new()` və `is_renewed()` təqdim edir
- `Uid` / `GuestUid`：İstifadəçi kimliyinin qablaşdırma növü, `val()` vasitəsilə `UInt64` identifikatoru əldə edilir
- `CookieError`：Konfiqurasiya yoxlaması xətası; `BadDomain`, `BadName` və `message()` daxildir

### Kodlaşdırma və sabitlər üçün köməkçi alətlər

- `b64url_encode(data)` / `b64url_decode(str)`：Doldurulmasız base64url kodlaşdırma və dekodlaşdırma
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：Domen adının standartlaşdırılması və sintaksis yoxlaması üçün köməkçi funksiyalar
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookie defolt adı, defolt yeniləmə saniyəsi, cihaz identifikatorunun bayt sayı və etibarlılıq müddətinin yuxarı həddi sabitləri
