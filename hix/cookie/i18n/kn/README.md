# hix/cookie

ಸ್ಥಿತಿ-ರಹಿತ ಡಿವೈಸ್ Cookie (ಪೂರ್ವನಿಯೋಜಿತ ಹೆಸರು `i`) ಹೊರಡಿಸುವಿಕೆ, ಸ್ವಯಂ ನವೀಕರಣ ಮತ್ತು ಅಸಿಂಕ್ರೊನಸ್ ಬಳಕೆದಾರ ಗುರುತು ತೆಗೆಯುವಿಕೆಯ ಮಧ್ಯವರ್ತಿ.

ಪ್ರತಿ ಡಿವೈಸ್ ಗುರುತು 16 ಬೈಟ್ ಕ್ರಿಪ್ಟೋಗ್ರಾಫಿಕ್ ಸೂಕ್ಷ್ಮಸಂಖ್ಯೆ ಮತ್ತು 3 ಬೈಟ್ ಹೊರಡಿಸುವ ದಿನಗಳನ್ನು 26 ಅಕ್ಷರಗಳ base64url ಸರಣಿಯಾಗಿ ಕೋಡ್ ಮಾಡಲಾಗುತ್ತದೆ; ಮೊದಲ ಭೇಟಿಯಲ್ಲಿ `HttpOnly` ದೀರ್ಘಾವಧಿ Cookie ಸ್ವಯಂ ವಿತರಿಸಲಾಗುತ್ತದೆ, ನವೀಕರಣ ಅಂತರವನ್ನು ತಲುಪಿದ ಬಳಿಕ ಸ್ವಯಂ ಸ್ಕ್ರೋಲಿಂಗ್ ನವೀಕರಣ ನಡೆಯುತ್ತದೆ, ಜೊತೆಗೆ ಅಗತ್ಯಕ್ಕೆ ಅನುಸಾರವಾಗಿ ಬಳಕೆದಾರ ಸೆಷನ್ ID ತಡಗ್ರಹಣೆಯನ್ನು ಬೆಂಬಲಿಸುತ್ತದೆ.

ಸಾರ್ವಜನಿಕ ಪರ್ಯಾಯ ಪಟ್ಟಿಯ ಆಧಾರದ ಮೇಲೆ ನೋಂದಾಯಿಸಬಹುದಾದ ಡೊಮೈನ್ eTLD+1 ಯನ್ನು ಸ್ವಯಂ ತೆಗೆದುಕೊಂಡು ಅಂಡರ್-ಡೊಮೈನ್‌ಗಳೆಡೆಗೆ Cookie ಹಂಚಿಕೆ ಮಾಡಬೇಕಾದರೆ, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) ಜೊತೆಗೆ ಬಳಸಿ.

## ಬಳಕೆ ಉದಾಹರಣೆ

`moon.pkg` ಒಳಗೆ ಹಂಚಿಕೆ ಮಾಡಿ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ಮಧ್ಯವರ್ತಿಯನ್ನು ವಿನ್ಯಾಸಗೊಳಿಸಿ ಮತ್ತು RPC ಪ್ರೊಸೆಸಿಂಗ್ ಫಂಕ್ಷನ್‌ನಲ್ಲಿ ಡಿವೈಸ್ ಮತ್ತು ಬಳಕೆದಾರ ಗುರುತನ್ನು ತೆಗೆಯಿರಿ:

```moonbit
// ಬಳಕೆದಾರ ಗುರುತು ಕ್ವೆರಿ ಕಾಲ್‌ಬ್ಯಾಕ್ ಇರುವ ಮಧ್ಯವರ್ತಿಯನ್ನು ನಿರ್ಮಿಸಿ
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ಒದಗಿಸಿದರೆ ವೀಕ್ಷಕ, ಶೂನ್ಯ ಅಲ್ಲದರೆ ಲಾಗಿನ್ ಆದ ಬಳಕೆದಾರ ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC ಪ್ರೊಸೆಸಿಂಗ್ ಫಂಕ್ಷನ್‌ನಲ್ಲಿ ಅಗತ್ಯಕ್ಕೆ ಅನುಸಾರವಾಗಿ ತೆಗೆಯಿರಿ (ಒಂದೇ ಬ್ಯಾಚ್‌ನಲ್ಲಿ ಫಲಿತಾಂಶ ಸ್ವಯಂ ಕ್ಯಾಶ್ ಆಗುತ್ತದೆ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ಇಂಟರ್ಫೇಸ್ ವಿವರಣೆ

### ಮಧ್ಯವರ್ತಿ ಮತ್ತು ಡೊಮೈನ್ ನೀತಿ

- `CookieI()`: ಮೂಲ ಡಿವೈಸ್ Cookie ಮಧ್ಯವರ್ತಿಯನ್ನು ನಿರ್ಮಿಸಿ (ಹೆಸರು `"i"`, ಕೇವಲ ಪ್ರಸ್ತುತ ಡೊಮೈನ್, ಮೂಲ 12 ದಿನಗಳ ನವೀಕರಣ)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ಅಸಿಂಕ್ರೊನಸ್ ಬಳಕೆದಾರ ಗುರುತು ಪರಿಹರಣೆ ಕಾಲ್‌ಬ್ಯಾಕನ್ನು ನಿರ್ಮಿಸಿ ಮತ್ತು ಅಳವಡಿಸಿ; ಇಲ್ಲಿನ `uid_head` ಆವೃತ್ತಿಗೆ `@srv.Request` ಅನ್ನು ಅತಿರಿಕವಾಗಿ ಪೂರೈಸಲಾಗುತ್ತದೆ
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie ಹೆಸರು, ಡೊಮೈನ್ ನೀತಿ, `Secure` ಗುಣಲಕ್ಷಣ ಮತ್ತು `X-Forwarded-Host` ಅನ್ನು ವಿಶ್ವಾಸ ಮಾಡಬೇಕೇ ಎಂಬುದನ್ನು ವಿನ್ಯಾಸಗೊಳಿಸಿ
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: ನವೀಕರಣ ಅಂತರ ಮತ್ತು ಸಮಯ ಮೂಲವನ್ನು ಸ್ಥಾಪಿಸಿ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: ಪ್ರಸ್ತುತ ಇನ್‌ಸ್ಟನ್ಸ್‌ಗೆ ಅಸಿಂಕ್ರೊನಸ್ ಬಳಕೆದಾರ ಗುರುತು ಪರಿಹಾರಕವನ್ನು ಸ್ಥಾಪಿಸಿ ಅಥವಾ ಬದಲಾಯಿಸಿ
- `CookieI::wrap(next)`: `@srv.Layer` ಅನ್ನು ಅನುಷ್ಠಾನಿಸಿ; ಡಿವೈಸ್ ಗುರುತು ಮತ್ತು ಕ್ವೆರಿ ಕಾಲ್‌ಬ್ಯಾಕನ್ನು ವಿನಿಮಯ ಗುಣಲಕ್ಷಣಗಳಲ್ಲಿ ನುಸುಳಿಸಿ, ಅಗತ್ಯಕ್ಕೆ ಅನುಸಾರವಾಗಿ `Set-Cookie` ಅನ್ನು ಬರೆಯಿರಿ
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, ಸ್ಥಿರ ಡೊಮೈನ್ ಅಥವಾ ಕಸ್ಟಮ್ ಪರಿಹರಣೆಯ `Domain` ನೀತಿಯನ್ನು ವ್ಯಾಖ್ಯಾನಿಸಿ

### ಗುರುತು ತೆಗೆಯುವಿಕೆ ಮತ್ತು ಡೇಟಾ ಪ್ರಕಾರಗಳು

- `extract_device(ctx)`: ಪ್ರಸ್ತುತ ಬ್ಯಾಚ್‌ನ `DeviceId` ಅನ್ನು ತೆಗೆಯಿರಿ; ಮಧ್ಯವರ್ತಿ ಅಳವಡಿಸಿಲ್ಲದಿದ್ದರೆ ತಾತ್ಕಾಲಿಕವಾಗಿ ಹೊಸ ಗುರುತನ್ನು ಉತ್ಪಾದಿಸಿ
- `extract_guest_uid(ctx)`: ವಿನ್ಯಾಸಗೊಳಿಸಿದ ಕ್ವೆರಿ ಕಾಲ್‌ಬ್ಯಾಕನ್ನು ಕರೆಯುತ್ತಾ `GuestUid` ಅನ್ನು ತೆಗೆಯಿರಿ (ಲಾಗಿನ್ ಇಲ್ಲದಿದ್ದರೆ `0`), ಮತ್ತು `extract_uid` ಜೊತೆಗೆ ಬ್ಯಾಚ್‌ನೊಳಗಿನ ಕ್ಯಾಶ್ ಅನ್ನು ಹಂಚಿಕೊಳ್ಳಿ
- `extract_uid(ctx)`: ಲಾಗಿನ್ ಆದ ಬಳಕೆದಾರರ `Uid` ಅನ್ನು ತೆಗೆಯಿರಿ; ಕ್ವೆರಿ `0` ವಾಪಸ್ ಕಳುಹಿಸಿದರೆ `NeedSignin` ಸ್ಥಿತಿ ದೋಷವನ್ನು ಹೊರತಂದಿಸಿ
- `DeviceId`: `to_bytes()`, `to_base64()` (22 ಅಕ್ಷರಗಳ ರೂಟಿಂಗ್ ಕೀ), `is_new()` ಮತ್ತು `is_renewed()` ಅನ್ನು ಒದಗಿಸುತ್ತದೆ
- `Uid` / `GuestUid`: ಬಳಕೆದಾರ ಗುರುತು ಪ್ಯಾಕೆಜಿಂಗ್ ಡೇಟಾ ಪ್ರಕಾರ; `val()` ಮೂಲಕ `UInt64` ಗುರುತನ್ನು ಪಡೆಯಿರಿ
- `CookieError`: ವಿನ್ಯಾಸ ಪರಿಶೀಲನಾ ದೋಷಗಳು; `BadDomain`, `BadName` ಮತ್ತು `message()` ಒಳಗೊಂಡಿವೆ

### ಕೋಡಿಂಗ್ ಮತ್ತು ಸ್ಥಿರಾಂಕ ಸಹಾಯಕಗಳು

- `b64url_encode(data)` / `b64url_decode(str)`: ಪ್ಯಾಡಿಂಗ್ ಇಲ್ಲದ base64url ಕೋಡಿಂಗ್ ಮತ್ತು ಡಿಕೋಡಿಂಗ್
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: ಡೊಮೈನ್ ಸಾಮಾನ್ಯೀಕರಣ ಮತ್ತು ವ್ಯಾಕರಣ ಪರಿಶೀಲನೆಗೆ ಸಹಾಯಕ ಫಂಕ್ಷನ್‌ಗಳು
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie ಮೂಲ ಹೆಸರು, ಮೂಲ ನವೀಕರಣ ಸೆಕೆಂಡ್‌ಗಳು, ಡಿವೈಸ್ ಗುರುತು ಬೈಟ್ ಸಂಖ್ಯೆ ಮತ್ತು ಮಾನ್ಯತೆ ಮಿತಿ ಸ್ಥಿರಾಂಕಗಳು
