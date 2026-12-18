# hix/cookie

ھالسىز ئۈسكۈنە Cookie (دەفاھى نام `i`) نى بېرىش، ئاپتوماتىك يېڭىلاش ۋە ئاسىنخرون ئىشلەتكۈچى مەخسۇسلىقىنى چىقىرىش ئارىلىق ھەمكارى.

ھەر بىر ئۈسكۈنە بەلگىسى 16 بىت كرىپتوگرافىك تاسادىپ سان ۋە 3 بىت بېرىش كۈن سانى بويىچە 26 ھەرپلىك base64url تىزىقىغا كودلىنىدۇ، بىرىنچى زىيارەتتە ئاپتوماتىك `HttpOnly` ئۇزۇن مۇددەتلىك Cookie بېرىلىدۇ، يېڭىلاش ئارىلىقىغا يەتكەندە ئاپتوماتىك يولغا چۈشۈپ يېڭىلىنىدۇ، شۇنداقلا ئېھتىياج بويىچە ئىشلەتكۈچى سەسسىيا ID نى كېچىككەن يۈكلەش قوللىشىلىدۇ.

ئەگەر ئومۇمىي سوڭلىق تىزىملىكىگە ئاساسەن قاتناشقان دومېن eTLD+1 نى ئاپتوماتىك چىقىرىپ، قىسىم ئارائىدا Cookie نى ھەمبەھىر قىلىش كېرەك بولسا، [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) بىلەن بىرگە ئىشلىتىڭ.

## ئىشلىتىش مىساللىرى

`moon.pkg` دا كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ئارىلىق ھەمكارنى تەڭشەپ RPC مەڭگۈر فۇنكسىيەسىدىن ئۈسكۈنە ۋە ئىشلەتكۈچى مەخسۇسلىقىنى چىقىرىڭ:

```moonbit
// ئىشلەتكۈچى مەخسۇسلىقى سوراۋ قايتۇرۇش يوللانغان ئارىلىق ھەمكارنى قۇرۇش
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL قايتۇرۇلۇشى زېيىرىكلىك مەنىدە، نۆل بولمىغان قىممەت كىرگۈزۈلگەن ئىشلەتكۈچى ID نى كۆرسىتىدۇ
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC مەڭگۈر فۇنكسىيەسىدە ئېھتىياج بويىچە چىقىرىش (ئوخشاش تۈركۈم ئىچىدە نەتىجە ئاپتوماتىك ھەۋىلىتىلىدۇ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ئارايۈز چۈشەندۈرۈشى

### ئارىلىق ھەمكار ۋە دومېن سىياسىتى

- `CookieI()`: دەفاھى ئۈسكۈنە Cookie ئارىلىق ھەمكارىنى قۇرۇش (نامى `"i"`، پەقەت نۆۋەتتىكى دومېن، دەفاھى 12 كۈنلۈك يېڭىلاش)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ئاسىنخرون ئىشلەتكۈچى مەخسۇسلىقى ھەل قىلىش قايتۇرۇشنى قۇرۇپ ئورۇنلاشتۇرۇش، ئىككىنچىسى قوشۇمچە `@srv.Request` قوبۇل قىلىدۇ
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie نامى، دومېن سىياسىتى، `Secure` خاسلىقى ۋە `X-Forwarded-Host` غا ئىشەنچ قۇيۇشنى تەڭشەش
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: يېڭىلاش ئارىلىقى ۋە سائات مەنبەسىنى بەلگىلەش
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: مەۋجۇت مىسالغا ئاسىنخرون ئىشلەتكۈچى مەخسۇسلىقى ھەل قىلىغۇچىنى تەڭشەش ياكى ئالماشتۇرۇش
- `CookieI::wrap(next)`: `@srv.Layer` نى ئىجرا قىلىدۇ، ئۈسكۈنە بەلگىسى ۋە سوراۋ قايتۇرۇشنى تەلەپ خاسلىقىغا كىرگۈزۈپ ئېھتىياج بويىچە `Set-Cookie` يازىدۇ
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only، مۇقىم دومېن ياكى مۆلچەرلىك ھەل قىلىش شەكلىدىكى `Domain` سىياسىتىنى بەلگىلەش

### مەخسۇسلىق چىقىرىش ۋە سان مەلۇمات تۈرلىرى

- `extract_device(ctx)`: نۆۋەتتىكى تۈركۈمنىڭ `DeviceId` نى چىقىرىش، ئارىلىق ھەمكار ئورۇنلاشتۇرۇلمىغان بولسا ۋاقىتلىق يېڭى بەلگە ھاسىل قىلىدۇ
- `extract_guest_uid(ctx)`: تەڭشەلگەن سوراۋ قايتۇرۇشنى قوغلاپ `GuestUid` نى چىقىرىش (كىرگۈزۈلمىگەن بولسا `0`)، ۋە `extract_uid` بىلەن ئوخشاش تۈركۈم ھەۋىلىتىشىنى ھەمبەھىر قىلىدۇ
- `extract_uid(ctx)`: كىرگۈزۈلگەن ئىشلەتكۈچىنىڭ `Uid` نى چىقىرىش، سوراۋ `0` قايتۇرسا `NeedSignin` ھالەت خاتالىقىنى كۆرسىتىدۇ
- `DeviceId`: `to_bytes()`، `to_base64()` (22 ھەرپلىك يول بەلگىسى)، `is_new()` ۋە `is_renewed()` نى تەمىنلەيدۇ
- `Uid` / `GuestUid`: ئىشلەتكۈچى مەخسۇسلىق قاپلاش تۈرلىرى، `val()` ئارقىلىق `UInt64` بەلگىسىنى ئېلىش
- `CookieError`: تەڭشەش تەكشۈرۈش خاتالىقى، `BadDomain`، `BadName` ۋە `message()` نى ئۆز ئىچىگە ئالىدۇ

### كودلاش ۋە تۇراقلىق قىممەت ياردەمچىلىرى

- `b64url_encode(data)` / `b64url_decode(str)`: تولۇقلانمىغان base64url كودلاش/دېكودلاش
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: دومېن نۆرمىلاشتۇرۇش ۋە سىنتاكسىس تەكشۈرۈش ياردەمچى فۇنكسىيەلىرى
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie دەفاھى نامى، دەفاھى يېڭىلاش سېكۇن، ئۈسكۈنە بەلگىسى بىت سانى ۋە ۋاقتى ئۈستى چەك تۇراقلىق قىممەتلىرى
