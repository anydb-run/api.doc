# hix/cookie

Middleware-ê belavkirina cookie-yê amûrê bê-rewş (navê domandî `i`), otomatîk nûvekirin û derxistina asînkron a nîşana bikarhêner.

Her nîşana amûrê ji 16 bayta rasthatinî kripto û 3 bayta rojên nûvekirinê wekî rêzika 26 tîp base64url tê kodkirin; di gihîştina yekem de cookie-yê dirêj-mêh `HttpOnly` bi xweş tê belavkirin, piştî gihîştina navbera nûvekirinê otomatîk nûve dibe, û her wiha derxistina hêdî-hêdî ya ID-yê seansa bikarhênerê li gorî pêdiviyê piştgirî dike.

Eger hewce be ku li ser lîsteya pişta giştî (Public Suffix List) navgîna dînamîk eTLD+1 bi xweş were derxistin da ku cookie di nav ber-doman de parve were, ji kerema xwe [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) bi kar bînin.

## Mînakî bikaranînê

Li `moon.pkg` de derxîne:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Middleware-ê saz bike û di fonksiyona hişkirina RPC de nîşana amûr û nîşana bikarhênerê derxîne:

```moonbit
// Middleware-ê bi callback-a lêgerîna nîşana bikarhênerê ava bike
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL dînder nîşan dide, ne-sifir ID-yê bikarhênerê guhertî ye
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Di fonksiyona hişkirina RPC de li gorî pêdiviyê derxîne (di nav heman pargoyê de encam bi xweş tê depokirin)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Ravekirina API-yê

### Middleware û polîsika navgînê

- `CookieI()`: Middleware-yê cookie-yê amûrê domandî ava dike (nav `"i"`, tenê navgîna niha, nûvekirina 12 rojane bi domandî)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Ava dike û callback-a lêçûna nîşana bikarhênerê asînkron ve girêdide, duyemînê bi destûra `@srv.Request` wergirtin
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Navê cookie, polîsika navgînê, taybetmendiya `Secure` û baweriya `X-Forwarded-Host` saz dike
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Navbera nûvekirinê û çavkaniya saetê diyar dike
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Ji bo nimûneya heye nûvekirina nîşana bikarhênerê asînkron saz dike an biguherîne
- `CookieI::wrap(next)`: `@srv.Layer` pêk tîne, nîşana amûr û callback-a lêgerînê bi xisûsîyeta daxwazê ve dide û li gorî pêdiviyê `Set-Cookie` dinivîse
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Polîsika `Domain` ya Host-Only, navgîna sazi an çareserîya serxweş diyar dike

### Derxistina nîşanê û cûreên daneyê

- `extract_device(ctx)`: `DeviceId` ya pargoyê niha derdixe, eger middleware neguheandî be, nîşaneke nû wekî demkî ava dike
- `extract_guest_uid(ctx)`: Callback-a lêgerîna saziyeyî bi kar tîne da ku `GuestUid` derxîne (ne-guhertî `0` e), û bi `extract_uid` ve di pargoyê de depoyê parve dike
- `extract_uid(ctx)`: `Uid` ya bikarhênera guhertî derdixe, eger lêgerîn `0` bide, xalê `NeedSignin` bikeve
- `DeviceId`: `to_bytes()`, `to_base64()` (rêzika 22 tîpa serekeya rêçkirinê), `is_new()` û `is_renewed()` pêşkêş dike
- `Uid` / `GuestUid`: Cûreya pêçana nîşana bikarhênerê, bi `val()` nîşana `UInt64` distîne
- `CookieError`: Xeateya kontrola saziyeyê, `BadDomain`, `BadName` û `message()` dihewîne

### Kodkirin û alîkarîyên domandî

- `b64url_encode(data)` / `b64url_decode(str)`: Kodkirin û vekodkirina base64url bê dagirtin (padding)
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Fonksiyonên alîkarî ji bo normalkirin û kontrola sînavê navgînê
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Navê domandî yê cookie, saniyeyê nûvekirina domandî, hejmara baytan nîşana amûrê û sînorê derbasbûnê
