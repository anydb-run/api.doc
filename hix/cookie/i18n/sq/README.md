# hix/cookie

Middleware për lëshimin, rinovimin automatik dhe nxjerrjen asinkrone të identitetit të përdoruesit për Cookie-të pa gjendje të pajisjes (emri parazgjedhor `i`).

Identifikuesi i çdo pajisjeje përbëhet nga një numër kriptografik rastësor 16-bajtësh dhe një kodim 3-bajtësh i ditëve qysh nga lëshimi, të shndërruara në një varg base64url prej 26 karakteresh. Gjatë vizitës së parë lëshohet automatikisht një Cookie afatgjatë me atributin `HttpOnly`; pasi kalon intervali i rinovimit, ajo rinovohet automatikisht me rrëshqitje, ndërkohë mbështetet edhe ngarkimi i vonuar sipas kërkesës i ID-së së seancës së përdoruesit.

Nëse nevojitet të nxirret automatikisht domeni i regjistrueshëm eTLD+1 duke u bazuar në listën e prapashtesave publike, për të ndarë Cookie-të ndërmjet nëndomeneve, përdorni së bashku [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Shembull përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurojeni middleware-n dhe nxirrni identitetin e pajisjes dhe atë të përdoruesit brenda funksionit të përpunimit RPC:

```moonbit
// Ndërtoni middleware-n me një funksion kthimi për kërkimin e identitetit të përdoruesit
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Një kthim 0UL tregon një vizitor; një vlerë jozero tregon ID-në e një përdoruesi të hyrë në llogari
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Nxirreni sipas nevojës brenda funksionit të përpunimit RPC (rezultatet ruhen automatikisht në koshin e të njëjtit grup)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Përshkrimi i ndërfaqes

### Middleware dhe politikat e domenit

- `CookieI()`: Ndërton middleware-n parazgjedhore për Cookie-të e pajisjes (emri `"i"`, vetëm për domenin aktual, me rinovim parazgjedhor pas 12 ditësh)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Ndërton dhe lidh një funksion kthimi asinkron për analizimin e identitetit të përdoruesit; versioni i dyti pranon gjithashtu `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfiguron emrin e Cookie-së, politikën e domenit, atributin `Secure` dhe nëse besohet `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Cakton intervalin e rinovimit dhe burimin e orës
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Cakton ose zëvendëson analizuesin asinkron të identitetit të përdoruesit për një instancë ekzistuese
- `CookieI::wrap(next)`: Realizon `@srv.Layer`, injekton identifikuesin e pajisjes dhe funksionin e kërkimit në atributet e kërkesës, si dhe shkruan `Set-Cookie` sipas nevojës
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Përcakton politikat `Domain` me llojin Host-Only, domen të fiksuar ose analizim të personalizuar

### Nxjerrja e identitetit dhe llojet e të dhënave

- `extract_device(ctx)`: Nxjerr `DeviceId` të grupit aktual; nëse middleware-ja nuk është lidhur, gjeneron përkohësisht një identifikues të ri
- `extract_guest_uid(ctx)`: Thërret funksionin e konfiguruar të kërkimit për të nxjerrë `GuestUid` (vlera `0` nëse përdoruesi nuk është i hyrë në llogari) dhe ndan koshin e grupit me `extract_uid`
- `extract_uid(ctx)`: Nxjerr `Uid` të përdoruesit të hyrë në llogari; nëse kërkimi kthen `0`, hedh gabimin e gjendjes `NeedSignin`
- `DeviceId`: Ofron `to_bytes()`, `to_base64()` (çelësi i rrugëtimit me 22 karaktere), `is_new()` dhe `is_renewed()`
- `Uid` / `GuestUid`: Lloje mbështjellëse për identitetin e përdoruesit; identifikuesin `UInt64` e merrni me `val()`
- `CookieError`: Gabime në vërtetimin e konfigurimit, duke përfshirë `BadDomain`, `BadName` dhe `message()`

### Ndihma për kodimin dhe konstantet

- `b64url_encode(data)` / `b64url_decode(str)`: Kodim dhe dekodim base64url pa mbushje
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Funksione ndihmëse për normalizimin e domenit dhe vërtetimin sintaksor
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstantet për emrin parazgjedhor të Cookie-së, numrin parazgjedhor të sekondave për rinovim, numrin e bajteve të identifikuesit të pajisjes dhe kufirin maksimal të afatit të vlefshmërisë
