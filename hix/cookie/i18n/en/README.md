# hix/cookie

Stateless device cookie (default name `i`) issuance, automatic renewal, and asynchronous user identity extraction middleware.

Each device identifier is encoded as a 26-character base64url string from 16 bytes of cryptographic randomness and 3 bytes of issuance days. On first visit, a long-lived `HttpOnly` cookie is automatically issued; once the renewal interval is reached, it is rolled forward automatically, while also supporting on-demand lazy loading of user session IDs.

To automatically extract the registrable domain (eTLD+1) via the Public Suffix List for cross-subdomain cookie sharing, pair with [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Usage Example

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configure the middleware and extract device and user identity in RPC handlers:

```moonbit
// Build middleware with a user identity lookup callback
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Return 0UL for guests; non-zero for logged-in user ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extract on demand in RPC handlers (results within the same batch are auto-cached)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## API Reference

### Middleware and Domain Policies

- `CookieI()`: Constructs the default device cookie middleware (name `"i"`, host-only, 12-day default renewal)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Construct and attach an async user identity resolution callback; the latter additionally receives `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Configure cookie name, domain policy, `Secure` attribute, and whether to trust `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Set the renewal interval and clock source
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Set or replace the async user identity resolver on an existing instance
- `CookieI::wrap(next)`: Implements `@srv.Layer`, injecting the device identifier and lookup callback into request properties and writing `Set-Cookie` as needed
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Define a `Domain` policy for host-only, fixed domain, or custom resolution

### Identity Extraction and Data Types

- `extract_device(ctx)`: Extracts the `DeviceId` for the current batch; generates a new identifier on the fly if no middleware is mounted
- `extract_guest_uid(ctx)`: Invokes the configured lookup callback to extract `GuestUid` (`0` when unauthenticated), sharing the intra-batch cache with `extract_uid`
- `extract_uid(ctx)`: Extracts the `Uid` for a logged-in user; throws a `NeedSignin` status error if the lookup returns `0`
- `DeviceId`: Provides `to_bytes()`, `to_base64()` (22-character routing key), `is_new()`, and `is_renewed()`
- `Uid` / `GuestUid`: User identity wrapper types; retrieve the `UInt64` identifier via `val()`
- `CookieError`: Configuration validation error, including `BadDomain`, `BadName`, and `message()`

### Encoding and Constant Helpers

- `b64url_encode(data)` / `b64url_decode(str)`: Unpadded base64url encoding and decoding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：Helper functions for domain normalization and syntax validation
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Constants for the default cookie name, default renewal seconds, device ID byte length, and maximum validity period
