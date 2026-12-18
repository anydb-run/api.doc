# hix/cookie

Brezstani _COOKIE_ za naprave (privzeto ime `i`): vmesnik za izdajo, samodejno obnavljanje in asinhrono izvlečenje identitete uporabnika.

Vsaka identiteta naprave je kodirana iz 16 baitov kriptografske naključnosti in 3 baitov dni izdaje v 26-znamenčno base64url vrstico; ob prvi obiski se samodejno izda `HttpOnly` _COOKIE_ z dolgo veljavnostjo, ko se doseže interval obnavljanja, se samodejno obnavlja, hkrati pa podpira po potrebi leno nalaganje ID seje uporabnika.

Če želite samodejno izvleči registracijsko domeno eTLD+1 na podlagi Seznami javnih sufiksov za deljenje _COOKIE_jev med poddomainami, uporabite [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Primer uporabe

Uvodenje v `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Nastavitev vmesnika in izvlečenje identitete naprave in uporabnika v RPC funkciji:

```moonbit
// Gradnja vmesnika s povratnim klicem za poizvedbo identitete uporabnika
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Vrnitev 0UL pomeni gosta, neničelna vrednost pomeni ID prijavljenega uporabnika
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Izvlečenje po potrebi v RPC funkciji (rezultati v istem sklopu se samodejno predpomnijo)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Opis vmesnika

### Vmesnik in strategija domene

- `CookieI()`: Ustvari privzeti vmesnik za _COOKIE_ naprave (ime `"i"`, samo trenutna domena, privzet interval obnavljanja 12 dni)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Ustvari in pripne asinhroni povratni klic za razlago identitete uporabnika, zadnji pa sprejme tudi `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Nastavi ime _COOKIE_ja, strategijo domene, lastnost `Secure` in ali je zaupanje v `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Nastavi interval obnavljanja in vir ura
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Za obstoječo instanco nastavi ali zamenja asinhroni razlagovalnik identitete uporabnika
- `CookieI::wrap(next)`: Implementira `@srv.Layer`, v lastnosti zahtevke izpopolni z identiteto naprave in povratnim klicem za poizvedbo ter po potrebi zapiše `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definira strategijo `Domain` za Host-Only, fiksno domeno ali razlago po meri

### Izvlečenje identitete in podatkovni tipi

- `extract_device(ctx)`: Izvleče `DeviceId` teče sklopa; če vmesnik ni priprt, pa začasno ustvari novo identiteto
- `extract_guest_uid(ctx)`: Prikliče nastavljen povratni klic in izvleče `GuestUid` (neprijavljen je `0`), deli predpomni s `extract_uid` v istem sklopu
- `extract_uid(ctx)`: Izvleče `Uid` prijavljenega uporabnika; če poizvedba vrne `0`, sproži stanje napake `NeedSignin`
- `DeviceId`: Ponuja `to_bytes()`, `to_base64()` (22-znamenčni usmerjevalni ključ), `is_new()` in `is_renewed()`
- `Uid` / `GuestUid`: Ovojni tipi identitete uporabnika, vrednost `UInt64` se dobi s `val()`
- `CookieError`: Napaka pri preverjanju nastavitve, vsebuje `BadDomain`, `BadName` in `message()`

### Kodiranje in pomožne konstante

- `b64url_encode(data)` / `b64url_decode(str)`: Enkodiranje/dekodiranje base64url brez polnila
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Pomožne funkcije za normalizacijo domene in preverjanje sintakse
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstante za privzeto ime _COOKIE_ja, privzet interval obnavljanja v sekundah, dolžino identitete naprave v bajtih in zgornjo mejo veljavnosti
