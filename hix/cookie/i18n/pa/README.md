# hix/cookie

ਸਟੇਟਲੈਸ ਡਿਵਾਈਸ Cookie (ਡਿਫਾਲਟ ਨਾਂ `i`) ਜਾਰੀ, ਆਪੇ ਨਵੀਂ ਕਰਨ ਅਤੇ ਅਸੰਕ੍ਰਿਤ ਯੂਜ਼ਰ ਪਛਾਣ ਨਿਕਾਸ਼ ਮਿਡਲਵੇਅਰ।

ਹਰ ਡਿਵਾਈਸ ਪਛਾਣ 16 ਬਾਈਟ ਕ੍ਰਿਪਟੋਗ੍ਰਾਫਿਕ ਰੈਂਡਮ ਅਤੇ 3 ਬਾਈਟ ਜਾਰੀ-ਦਿਨਾਂ ਨੂੰ 26-ਅੱਖਰ base64url ਸਤਰ ਵਜੋਂ ਕੋਡ ਕੀਤੀ ਜਾਂਦੀ ਹੈ; ਪਹਿਲੀ ਵਾਰੀ ਆਉਣ 'ਤੇ ਆਪੇ `HttpOnly` ਲੰਬੇ-ਮੁੱਦਤ Cookie ਜਾਰੀ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਨਵੀਂ-ਕਰਨ ਅੰਤਰਾਲ ਪੂਰਾ ਹੋਣ 'ਤੇ ਆਪੇ ਰੋਲਿੰਗ ਨਵੀਂ ਕੀਤਾ ਜਾਂਦਾ ਹੈ, ਇਸੇ ਸਮੇਂ ਚਾਹੇ-ਜਿੱਥੇ ਯੂਜ਼ਰ ਸੈਸ਼ਨ ID ਲੇਜ਼ੀ-ਲੋਡ ਦਾ ਸਮਰਥਨ ਵੀ ਹੈ।

ਜੇਕਰ ਪਬਲਿਕ ਸੱਫ਼ਿਕਸ ਸੂਚੀ 'ਤੇ ਆਧਾਰ ਕਰਕੇ ਰਜਿਸਟਰੇਬਲ ਡੋਮੇਨ eTLD+1 ਆਪੇ ਨਿਕਾਲਣਾ ਹੋਵੇ ਤਾਂ ਸਬ-ਡੋਮੇਨਾਂ ਵਿੱਚ Cookie ਸਾਂਝਾ ਕਰਨ ਲਈ, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) ਨਾਲ ਜੋੜੋ।

## ਵਰਤੋਂ ਦਾ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਲਿਆਉਣ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

ਮਿਡਲਵੇਅਰ ਕਨਫਿਗਰ ਕਰੋ ਅਤੇ RPC ਹੈਂਡਲਰ ਫੰਕਸ਼ਨਾਂ ਵਿੱਚ ਡਿਵਾਈਸ ਅਤੇ ਯੂਜ਼ਰ ਪਛਾਣ ਨਿਕਾਲੋ:

```moonbit
// ਯੂਜ਼ਰ ਪਛਾਣ ਲੁੱਕਅਪ ਕਾਲਬੈਕ ਨਾਲ ਮਿਡਲਵੇਅਰ ਬਣਾਓ
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ਮੇਹਮਾਨ ਦਾ ਹਵਾਲਾ ਹੈ, ਗੈਰ-ਜੀਰੋ ਲੌਗ-ਇਨ ਯੂਜ਼ਰ ID ਦਾ
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC ਹੈਂਡਲਰ ਫੰਕਸ਼ਨ ਵਿੱਚ ਚਾਹੇ-ਜਿੱਥੇ ਨਿਕਾਲੋ (ਇੱਕੋ ਬੈਚ ਵਿੱਚ ਨਤੀਜੇ ਆਪੇ ਕੈਸ਼ ਕੀਤੇ ਜਾਂਦੇ ਹਨ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## ਇੰਟਰਫੇਸ ਵੇਰਣਨ

### ਮਿਡਲਵੇਅਰ ਅਤੇ ਡੋਮੇਨ ਨੀਤੀ

- `CookieI()`: ਡਿਫਾਲਟ ਡਿਵਾਈਸ Cookie ਮਿਡਲਵੇਅਰ ਬਣਾਏ (ਨਾਂ `"i"`, ਸਿਰਫ਼ ਮੌਜੂਦਾ ਡੋਮੇਨ, ਡਿਫਾਲਟ 12-ਦਿਨ ਨਵੀਂ ਕਰਨ)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: ਅਸੰਕ੍ਰਿਤ ਯੂਜ਼ਰ ਪਛਾਣ ਰਿਜ਼ੋਲੁਸ਼ਨ ਕਾਲਬੈਕ ਬਣਾ ਕੇ ਟਾਂਕੋ; ਬਾਅਤਲਾ ਵਾਲਾ ਅਲਾਵਾ ਕਰਕੇ `@srv.Request` ਲੈਂਦਾ ਹੈ
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie ਨਾਂ, ਡੋਮੇਨ ਨੀਤੀ, `Secure` ਅਤੇ `X-Forwarded-Host` 'ਤੇ ਬਿਸ਼ਵਾਸ਼ ਕਰਨਾ ਸੈੱਟ ਕਰੋ
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: ਨਵੀਂ-ਕਰਨ ਅੰਤਰਾਲ ਅਤੇ ਘੜੀ ਸਰੋਤ ਸੈੱਟ ਕਰੋ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: ਮੌਜੂਦਾ ਇੰਸਟੈਂਸ ਲਈ ਅਸੰਕ੍ਰਿਤ ਯੂਜ਼ਰ ਪਛਾਣ ਰਿਜ਼ੋਲਵਰ ਸੈੱਟ ਜਾਂ ਬਦਲੋ
- `CookieI::wrap(next)`: `@srv.Layer` ਲਾਗੂ ਕਰਦਾ ਹੈ, ਡਿਵਾਈਸ ਪਛਾਣ ਅਤੇ ਲੁੱਕਅਪ ਕਾਲਬੈਕ ਰਿਕੁੈਸਟ ਆਕੜਿਆਂ ਵਿੱਚ ਠੇਸ ਕੇ ਚਾਹੇ-ਜਿੱਥੇ `Set-Cookie` ਲਿਖਦਾ ਹੈ
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, ਫਿਕਸਡ ਡੋਮੇਨ ਜਾਂ ਕਸ਼ਮ ਡਾਫਿਨਿਸ਼ਨ ਰਿਜ਼ੋਲੁਸ਼ਨ ਦੇ `Domain` ਨੀਤੀ ਪਰਿਭਾਸ਼ਿਤ ਕਰੋ

### ਪਛਾਣ ਨਿਕਾਸ਼ ਅਤੇ ਡਾਟਾ ਟਾਈਪ

- `extract_device(ctx)`: ਮੌਜੂਦਾ ਬੈਚ ਦਾ `DeviceId` ਨਿਕਾਲੋ; ਜੇਕਰ ਮਿਡਲਵੇਅਰ ਟਾਂਕਿਆ ਨਹੀਂ ਤਾਂ ਅਸਲੀ ਨਵੀਂ ਪਛਾਣ ਬਣਾਈ ਜਾਂਦੀ ਹੈ
- `extract_guest_uid(ctx)`: ਕਨਫਿਗਰ ਕੀਤਾ ਲੁੱਕਅਪ ਕਾਲਬੈਕ ਚਲਾ ਕੇ `GuestUid` ਨਿਕਾਲੋ (ਨਹੀਂ ਲੌਗ-ਇਨ ਹੋਣ 'ਤੇ `0`), ਅਤੇ `extract_uid` ਨਾਲ ਬੈਚ-ਅੰਦਰ ਕੈਸ਼ ਸਾਂਝਾ ਕਰੇ
- `extract_uid(ctx)`: ਲੌਗ-ਇਨ ਯੂਜ਼ਰ ਦਾ `Uid` ਨਿਕਾਲੋ; ਜੇਕਰ ਲੁੱਕਅਪ `0` ਵਾਪਸ ਕਰੇ ਤਾਂ `NeedSignin` ਸਟੇਟਸ ਗਲਤੀ ਛੁੱਟੀ ਜਾਂਦੀ ਹੈ
- `DeviceId`: `to_bytes()`, `to_base64()` (22-ਅੱਖਰ ਰਾਊਟਿੰਗ ਕੀ), `is_new()` ਅਤੇ `is_renewed()` ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ
- `Uid` / `GuestUid`: ਯੂਜ਼ਰ ਪਛਾਣ ਰੈਪਰ ਟਾਈਪ, `val()` ਰਾਹੀਂ `UInt64` ਪਛਾਣ ਪਾਏ ਜਾਂਦੇ ਹਨ
- `CookieError`: ਕਨਫਿਗਰੇਸ਼ਨ ਜਾਂਚ ਗਲਤੀ, ਜਿਸ ਵਿੱਚ `BadDomain`, `BadName` ਅਤੇ `message()` ਸ਼ਾਮਲ ਹੈ

### ਕੋਡਿੰਗ ਅਤੇ ਸਥਾਈ ਸਹਾਇਕ

- `b64url_encode(data)` / `b64url_decode(str)`: ਫਿਲ-ਹੀਣ base64url ਐਨਕੋਡ/ਡੀਕੋਡ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: ਡੋਮੇਨ ਨਾਰਮਲਾਈਜ਼ੇਸ਼ਨ ਅਤੇ ਸੰਕਰਮਣ ਜਾਂਚ ਸਹਾਇਕ ਫੰਕਸ਼ਨ
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie ਡਿਫਾਲਟ ਨਾਂ, ਡਿਫਾਲਟ ਨਵੀਂ-ਕਰਨ ਸਕਿੰਟ, ਡਿਵਾਈਸ ਪਛਾਣ ਬਾਈਟ ਗਿਣਤੀ ਅਤੇ ਮੁੱਦਤ ਉੱਪਰੀ ਸੀਮਾ ਸਥਾਈ
