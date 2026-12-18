# hix/cookie

አንጻባረት-ሌለው የመሣሪያ Cookie (ባህላዊ ስም `i`) ማዘጋጀት፣ ራስ-ሻጋር ማራመድ ማዘጋጀት እና እርግጠኛ-ሌላ የተጠቃሚ መለያ ማውጣት መካከለኛ አገልጋይ።

እያንዳንዱ የመሣሪያ መለያ በ16 ባይት ዋስጥ-ሪያንዶም ቁጥርና በ3 ባይት የማዘጋጀት ቀናት ተከፍፍለው ወደ 26 ፊደል base64url ሰገድ ይቀየራል፤ የመጀመሪያው ጊዜ ሲደረስ `HttpOnly` ረጅም-ጊዜ Cookie በራስ-ሻጋር ይሰጣል፣ የማራመድ ክፍተቱ ሲሙጽ ግን በራስ-ሻጋር ማራመድ ይሳለፍ፣ እንዲሁም በአስፈላጊነት ደንብ ድን ማጣኔት የተጠቃሚ ክፍል-ጊዜ ID ይደግፋል።

ከፋሽም-ክፍል (public suffix) ዝርዝር ላይ በመሰረት አስተዳደራዊ-መለያ eTLD+1 በራስ-ሻጋር ለማውጣትና በሁራዊ-መሣሪያ (subdomain) መካከል Cookie ለማከፋፈል፣ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)።

## የመጠቀም ምሳሌ

በ `moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

መካከለኛ አገልጋይን ያዋቅዱና በ RPC አቀራረቢ ክፍል ውስጥ የመሣሪያንና የተጠቃሚ መለያን ያውጡ፦

```moonbit
// የተጠቃሚ መለያ ፍለጋ ግብ-መመለሻ ያለው መካከለኛ አገልጋይ ማጭን
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ሲመለስ ተወዳዳሪ (guest) ማለት ነው፤ ዜሮ ያልሆነ ሲሆን የገባ ተጠቃሚ ID ነው
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// በ RPC አቀራረቢ ክፍል ውስጥ በአስፈላጊነት ደንብ ያውጡ (በአንድ ቡድን ውስጥ ውጤት በራስ-ሻጋር ይቀመጣል)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## የተገኛ (interface) መግለጫ

### መካከለኛ አገልጋይና የመሣሪያ-ስም (domain) መርህ

- `CookieI()`፦ ባህላዊ መሣሪያ Cookie መካከለኛ አገልጋይ ማጭን (ስም `"i"`፣ የአሁን domain ብቻ፣ ባህላዊ 12 ቀን ማራመድ)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`፦ እርግጠኛ-ሌላ የተጠቃሚ መለያ ማብራሪያ ግብ-መመለሻ ማጭንና ማያያዝ፣ ሁለተኙ ተጨማሪ `@srv.Request` ይቀበላል
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`፦ የCookie ስም፣ የdomain መርህ፣ `Secure` ባህሪ እና `X-Forwarded-Host` መታመን ወይም መተው ማዋቀር
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`፦ የማራመድ ክፍተትንና የጊዜ ምንጭን ማስገባት
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`፦ ለሆነ ቅጣት እርግጠኛ-ሌላ የተጠቃሚ መለያ ማብራሪያ ማስገባት ወይም መተካት
- `CookieI::wrap(next)`፦ `@srv.Layer` ማረጋገጥ፣ የመሣሪያ መለያንና ፍለጋ ግብ-መመለሻን ወደ ይጋጥሚ ባህሪዎች ማስገባትና በአስፈላጊነት ደንብ ወደ `Set-Cookie` መጻፍር
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`፦ Host-Only፣ ግድ-ቆመ domain ወይም የተለየ ማብራሪያ `Domain` መርህ ማገድ

### የመለያ ማውጣትና የረብሳ ዓይነቶች

- `extract_device(ctx)`፦ የአሁን ቡድን `DeviceId` ማውጣት፤ መካከለኛ አገልጋይ ሳይያዝ ከሆነ ጊዜያዊ አዲስ መለያ ማስፈጽሙ
- `extract_guest_uid(ctx)`፦ የተዋቀረ ፍለጋ ግብ-መመለሻን ይጠራ ከሆነ `GuestUid` ማውጣት (ያልገባ ከሆነ `0`)፣ ከ `extract_uid` ጋር በቡድን ውስጥ የተጋራ ማከማቻ ይጫወታል
- `extract_uid(ctx)`፦ የገባ ተጠቃሚ `Uid` ማውጣት፤ ፍለጋው `0` ከመልሰ `NeedSignin` ሁነታ ስሕተት ይወጣል
- `DeviceId`፦ `to_bytes()`፣ `to_base64()` (22 ፊደል መስፈጫ)፣ `is_new()` እና `is_renewed()` ይሰጣል
- `Uid` / `GuestUid`፦ የተጠቃሚ መለያ ጋገጭ ዓይነት፣ በ `val()` `UInt64` መለያ ይገኛል
- `CookieError`፦ የማዋቀሪያ ፈተና ስሕተት፣ `BadDomain`፣ `BadName` እና `message()` ያጠቃል

### ምስክርና ጠንካራ ቁጥሮች ረዳት

- `b64url_encode(data)` / `b64url_decode(str)`፦ ገጽ (padding) የሌለው base64url ምስክር/ማብራሪያ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`፦ የdomain ማስተካከልና የግዛት ፈተና ረዳት ጥገሞች
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`፦ የCookie ባህላዊ ስም፣ ባህላዊ የማራመድ ሰከንዶች፣ የመሣሪያ መለያ ባይት ብዛትና የሠራ-ጊዜ ገደግ ጠንካራ ቁጥሮች
