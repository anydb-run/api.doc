# hix/cookie

Middleware para sa pagbibigay ng stateless na device Cookie (default na pangalan: `i`), awtomatikong pagpa-renew, at asinkronong pagkuha ng user identity.

Bawat device identifier ay in-encode mula sa 16-byte cryptographic random at 3-byte na renewal days bilang 26-character base64url string; sa unang pagbisita, awtomatikong ibinibigay ang `HttpOnly` na mahahabang Cookie; pagkatapos ng renewal interval, awtomatikong pinapa-renew; at sinusuportahan ang on-demand na lazy-loading ng user session ID.

Kung nais mong awtomatikong kuin ang registrable domain na eTLD+1 batay sa Public Suffix List para sa cross-subdomain na Cookie sharing, gamitin ang [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Halimbawa ng Paggamit

Ilagay sa `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

I-configure ang middleware at kuin ang device at user identity sa RPC handler function:

```moonbit
// Gumawa ng middleware na may user identity query callback
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Ang pagbabalik ng 0UL ay kumakatawan sa guest, ang non-zero ay kumakatawan sa logged-in user ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Kuin on-demand sa RPC handler function (auto-cached ang mga resulta sa loob ng parehong batch)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Paliwanag ng Interface

### Middleware at Domain Strategy

- `CookieI()`: Bumubuo ng default na device Cookie middleware (pangalan `"i"`, kasalukuyang domain lamang, default na 12-araw na renewal)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Bumubuo at nakakakabit ng asinkronong user identity resolution callback; ang pangalawa ay karapatang tumatanggap ng `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: I-configure ang Cookie name, domain strategy, `Secure` attribute, at kung tinitiwakan ang `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Itakda ang renewal interval at clock source
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Itakda o palitan ang asinkronong user identity resolver sa naaari nang instance
- `CookieI::wrap(next)`: Ginagawa ang `@srv.Layer`, iniiinject ang device identifier at query callback sa request properties at binubullang `Set-Cookie` on demand
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Tinutukoy ang Host-Only, fixed domain, o custom resolution na `Domain` strategy

### Pagkuha ng Identity at mga Data Type

- `extract_device(ctx)`: Kuin ang `DeviceId` ng kasalukuyang batch; kung hindi nakakabit ang middleware, pansamantalang ginagawa ang bagong identifier
- `extract_guest_uid(ctx)`: Tumutukoy ng na-configure na query callback upang kuin ang `GuestUid` (0 kung hindi na-log in), at ginagamit ang parehong batch cache na `extract_uid`
- `extract_uid(ctx)`: Kuin ang `Uid` ng logged-in user; kung `0` ang binabalik ng query, tinutapon ang `NeedSignin` status error
- `DeviceId`: Naglalaman ng `to_bytes()`, `to_base64()` (22-character na route key), `is_new()` at `is_renewed()`
- `Uid` / `GuestUid`: User identity wrapper types; kuha ng `UInt64` identifier gamit ang `val()`
- `CookieError`: Configuration validation error; naglalaman ng `BadDomain`, `BadName`, at `message()`

### Encoding at Constants na Helper

- `b64url_encode(data)` / `b64url_decode(str)`: Walang padding na base64url encode at decode
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Domain normalization at syntax validation na helper functions
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie default name, default renewal seconds, device ID na bilang ng bytes, at expiry limit na constants
