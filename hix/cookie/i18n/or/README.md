# hix/cookie

ଅସ୍ଥାୟୀ ଡେଭାଇସ Cookie (ମୌଳିକ ନାମ `i`) ନିଷ୍କାସନ, ସ୍ୱୟଂଚାଳିତ ନବୀକରଣ ଓ ଅସିଂକ୍ରୋନସ୍ ଉପଯୋଗୀ ପରିଚୟ ପ୍ରତ୍ୟାହାର ମଧ୍ୟବର୍ତ୍ତୀ।

ପ୍ରତ୍ୟେକ ଡେଭାଇସ ଆଭିଧାନ ୧୬ ବାଇଟ୍ କ୍ରୀମତ୍ତକ ଅବିନୀତ ସଂଖ୍ୟା ଓ ୩ ବାଇଟ୍ ନିଷ୍କାସନ ଦିନକୁ ୨୬ ଅକ୍ଷର base64url ଅବ୍ୟବହାରରେ କୋଡ଼ିଂ ହୁଏ, ପ୍ରଥମେ ପରିଦର୍ଶନରେ ସ୍ୱୟଂଚାଳିତ ଭାବେ `HttpOnly` ଦୀର୍ଘ ଅବକାଳ Cookie ପ୍ରଦାନ ହୁଏ, ନବୀକରଣ ଅନ୍ତରାଳ ପୂର୍ତ୍ତୀ ହେଲେ ସ୍ୱୟଂଚାଳିତ ଘୁ

ଯଦି ସାର୍ବଜନୀନ ସ୍ଵୀକ୍ଷୀତ ତାଲିକା ଉପରେ ଆଧାରିତ ଭାବରେ ପଞ୍ଜୀକୃତ ଯୋଗ୍ୟ ଡୋମେନ୍ eTLD+1 ସ୍ୱତଃସ୍ୱତଃ ଉଦ୍ଧାର କରି ସବ୍-ଡୋମେନ୍ ମଧ୍ୟରେ Cookie ସେୟାର କରିବାକୁ ଚାହାଁନ୍ତି, ତେବେ [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) ସହିତ ବ୍ୟବହାର କରନ୍ତୁ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଆବଶ୍ୟକ କରିବା:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ମିଡଲୱେୟାର୍ ପରିବର୍ତ୍ତନ କରନ୍ତୁ ଏବଂ RPC ପ୍ରୋକ୍ସେସିଂ ଫଙ୍କ୍ସନରେ ଡିଭାଇସ୍ ଓ ପ୍ରଯୁକ୍ତକର୍ତ୍ତା ପରିଚୟ ଉଦ୍ଧାର କରନ୍ତୁ:

```moonbit
// ପ୍ରଯୁକ୍ତକର୍ତ୍ତା ପରିଚୟ ପ୍ରଶ୍ନାବଳୀ କ୍ୟାବ୍‌ବ୍ୟାକ୍ ସହିତ ମିଡଲୱେୟାର୍ ସ୍ୱରୂପୀକରଣ
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ପ୍ରତିନିଧି କରେ ଅତିଥି, ଅଶୂନୀୟ ପ୍ରତିନିଧି କରେ ପ୍ରବେଶକରୀ ପ୍ରଯୁକ୍ତକର୍ତ୍ତା ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC ପ୍ରୋକ୍ସେସିଂ ଫଙ୍କ୍ସନରେ ଆବଶ୍ୟକତା ଅନୁଯାୟୀ ଉଦ୍ଧାର (ଏକ ବ୍ୟାଚ୍ ମଧ୍ୟରେ ଫଳାଫଳ ସ୍ୱୟଂ କ୍ୟାଶ୍)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ଇଣ୍ଟରଫେସ୍ ବୃତ୍ତାନ୍ତ

### ମିଡଲୱେୟାର୍ ଓ ଡୋମେନ୍ ନୀତି

- `CookieI()`: ମୂଳାମୂଳିକ ଡିଭାଇସ୍ Cookie ମିଡଲୱେୟାର୍ ସ୍ୱରୂପୀକରଣ (ନାମ `"i"`, କେବଳ ସା
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ଅସଂକ୍ରାନ୍ତ ଉପଯୋଗକର୍ତ୍ତା ପରିଚୟ ବିଶ୍ଳେଷଣ ପ୍ରତିକ୍ରିୟା ନିର୍ମାଣ କରି ଲାଗୁନ କରାଯାଏ, ଦ୍ୱିତୀୟ କର୍ମକ୍ରମଟି ଅତିରିକ୍ତ ଭାବରେ `@srv.Request` ଗ୍ରହଣ କରେ
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: କୁକି ନାମ, ଡୋମେନ୍ ନୀତି, `Secure` ଗୁଣ ଓ `X-Forwarded-Host` ଅଭିବେଦନାର ବିଶ୍ୱସନୀୟତା ସୂଚକର ସଂରଚନା
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: ପୁନର୍ବିନ୍ୟାସ ଅନ୍ତରାଳ ଓ ଘଣ୍ଟା ସୂତ୍ର ନିର୍ଦ୍ଧାରଣ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: ପୂର୍ବରୁ ବିଦ୍ୟମା ଉଦାହରଣ ପାଇଁ ଅସଂକ୍ରାନ୍ତ ଉପଯୋଗକର୍ତ୍ତା ପରିଚୟ ବିଶ୍ଳେଷକ ସ୍ଥାପନ କିମ୍ବା ପରିବର୍ତ୍ତନ
- `CookieI::wrap(next)`: `@srv.Layer` ସମ୍ପାଦନ କରେ, ଡିଭାଇସ ଚିହ୍ନାଙ୍କ ଓ ପ୍ରଶ୍ନାବ୍ଳି ପ୍ରତିକ୍ରିୟାକୁ ପ୍ରାର୍ଥନା ଗୁଣରେ ନିଃସେଚନ କରେ ଓ ଆବଶ୍ୟକତା ଅନୁସାରେ `Set-Cookie` ଲେଖିତା
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, ଠାବ ଡୋମେନ୍ କିମ୍ବା କଷ୍ଟମ ବିଶ୍ଳେଷଣ `Domain` ନୀତି ନିର୍ଦ୍ଧାରଣ

### ପରିଚୟ ନିଷ୍କାସନ ଓ ତଥ୍ୟ ପ୍ରକାର

- `extract_device(ctx)`: ବର୍ତ୍ତମାନ ଗୋଷ୍ଠୀର `DeviceId` ନିଷ୍କାସନ; ମଧ୍ୟବର୍ତ୍ତୀ ଲାଗୁନ ନହେଲେ ଅସ୍ଥାୟୀ ନୂତନ ଚିହ୍ନାଙ୍କ ଉତ୍ପାଦନ
- `extract_guest_uid(ctx)`: ସଂରଚିତ ପ୍ରଶ୍ନାବ୍ଳି ପ୍ରତିକ୍ରିୟା ମାଧ୍ୟମରେ `GuestUid` ନିଷ୍କାସନ (ଲଗିନ୍ ନହେଲେ `0`), ଏବଂ `extract_uid` ସହ ଗୋଷ୍ଠୀ-ଭିତର କେଶ୍ ଅଭାବ
- `extract_uid(ctx)`: ଲଗିନ୍-କୃତ ଉପଯୋଗକର୍ତ୍ତାର `Uid` ନିଷ୍କାସନ; ଯଦି ପ୍ରଶ୍ନାବ୍ଳି ଫଳାଫଳ `0` ହୁଏ ତେବେ `NeedSignin` ଅବସ୍ଥା ତ୍ରୁଟି ଉତ୍ସର୍ଜନ
- `DeviceId`: `to_bytes()`, `to_base64()` (୨୨ ଅକ୍ଷର ରାଉଟିଂ କୀ), `is_new()` ଓ `is_renewed()` ପ୍ରଦାନ କରେ
- `Uid` / `GuestUid`: ଉପଯୋଗକର୍ତ୍ତା ପରିଚୟ ପ୍ରାପ୍ତି ପ୍ରକାର, `val()` ମାଧ୍ୟମରେ `UInt64` ଚିହ୍ନାଙ୍କ ଲାଭ
- `CookieError`: ସଂରଚନା ପ୍ରମାଣନ ତ୍ରୁଟି, ଯାହାରେ `BadDomain`, `BadName` ଓ `message()` ରହିଛି

### କୋଡ଼ିଂ ଓ ସ୍ଥିରାଙ୍କ ସହାୟକ

- `b64url_encode(data)` / `b64url_decode(str)`: ପାଡିଂ-ରହିତ base64url କୋଡ଼ିଂ/ଡି-କୋଡ଼ିଂ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: ଡୋମେନ୍ ସ୍ୱଚ୍ଛଳୀକରଣ ଓ ବ୍ୟାକରଣ ପ୍ରମାଣନ ସହାୟକ ଫଳନ
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: କୁକି ସମ୍ବୃତ୍ତ ନାମ, ସମ୍ବୃତ୍ତ ପୁନର୍ବିନ୍ୟାସ ସେକେଣ୍ଡ, ଡିଭାଇସ ଚିହ୍ନାଙ୍କ ବାଇଟ୍ ସଂଖ୍ୟା ଓ କାର୍ଯ୍ୟକାଳ ଉଚ୍ଚସୀମା ସ୍ଥିରାଙ୍କ
