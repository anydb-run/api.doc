# hix/cookie

Canolradd i anfon Cocos dyfeisiau di-ystadledd (enw newyddion `i`), adnewyddu awtomatig a thynnu hunaniaeth defnyddwyr yn ansync.

Mae pob adnabyddydd dyfais wedi'i amgodi o 16 beit o arhap cryfddeirgol a 3 beit o ddiweddau anfon i llinell base64url 26 nod; ar ymweliad cyntaf, anfonir Cookie hir-iâd `HttpOnly` yn awtomatig; ar ôl cyrraedd y gwrthrych adnewyddu, mae'n adnewyddu'n llithro'n awtomatig, gan gefnogaeth llwytho arafiad ar ofyn o ID sesiwn defnyddiwr hefyd.

Os oes angen dynnu'n awtomatig y domain cofrestradwy eTLD+1 yn seiliedig ar y Rhestr Oes Gyhoeddus i rannu Cocos ar draws is-domeiniau, defnyddiwch gyda [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Enghreifftiau defnyddio

Cyflwynwch mewn `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Cyfunnodwch y canolradd a thynnwch hunaniaeth dyfais a defnyddiwr mewn ffwythiannau prosesu RPC:

```moonbit
// Adeiladu canolradd gyda chwalfa ymgynullt hunaniaeth defnyddwyr
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Dychwelyd 0UL ar gyfer teithwyr; gwerth gwael yn dynodi ID defnyddiwr wedi mewngofnodi
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Tynnu ar ofyn mewn ffwythiannau prosesu RPC (canlyniadau mewn un part wedi'u paratoi'n awtomatig)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Manylebau rhyngwyneb

### Canolradd a strategaethau domain

- `CookieI()`: Adeiladu canolradd Cookie dyfais newyddion (enw `"i"`, domain presennol yn unig, adnewyddu 12 diwrnod yn newyddion)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Adeiladu a chydlynnu chwalfa dadansoddu hunaniaeth defnyddwyr ansync; mae'r olaf yn derbyn `@srv.Request` yn ychwanegol
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cyfunnod enw Cookie, strategaeth domain, priodwedd `Secure` a'r na ychwaesu ystyriaeth i `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Gosod y gwrthrych adnewyddu a chynnyll y gloch
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Gosod neu amnewid y dadansoddwr hunaniaeth defnyddwyr ansync ar enghraifft sydd yn bodoli
- `CookieI::wrap(next)`: Gweithredu `@srv.Layer`, gollwng adnabyddydd dyfais a chwalfa ymgynullt i briodweddau cais ac ysgrifennu `Set-Cookie` ar ofyn
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Diffinio strategaethau `Domain` Host-Only, domain sefydlog neu ddehongliad personol

### Tynnu hunaniaeth a mathau data

- `extract_device(ctx)`: Tynnu `DeviceId` y part presennol; os na ydy canolradd wedi'i gollwng, creir adnabyddydd newydd dros dro
- `extract_guest_uid(ctx)`: Galw'r chwalfa ymgynullt wedi'i gyfunnodu i dynnu `GuestUid` (`0` os heb fewngofnodi), gan rannu paratoi part â `extract_uid`
- `extract_uid(ctx)`: Tynnu `Uid` defnyddiwr wedi mewngofnodi; os ydych y cwestiwn yn dychwelyd `0`, rhoddir gwall sefyllfa `NeedSignin`
- `DeviceId`: Darparu `to_bytes()`, `to_base64()` (allwedd llwybr 22 nod), `is_new()` a `is_renewed()`
- `Uid` / `GuestUid`: Mathau pwysau hunaniaeth defnyddiwr; cael adnabyddydd `UInt64` drwy `val()`
- `CookieError`: Gwall dilysrwydd cyfunnodu, yn cynnwys `BadDomain`, `BadName` a `message()`

### Amgodio a gwanodau cysonion

- `b64url_encode(data)` / `b64url_decode(str)`: Amgodi a dadgodi base64url heb lenwi
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Ffwythiannau help ar gyfer sefydlogi domain a dilysrwydd syniadur
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cysonion enw newyddion Cookie, eiliadau adnewyddu newyddion, nifer beidau adnabyddydd dyfais a chearnod cyfnod dilys
