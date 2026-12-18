# hix/cookie/psl

Registrable domain resolution and Cookie domain policy extension based on the Public Suffix List.

Strips multi-level public suffixes via a built-in rule set and validates ports and illegal characters, providing a `CookieDomain` policy for automatic cross-subdomain Cookie sharing in [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Usage Examples

Add the import in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automatically extracts the registrable domain from the request and shares device Cookies:

```moonbit
// Automatically sets the Cookie Domain for api.example.com.cn to example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Independently parses and validates a registrable domain
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## API Reference

- `auto_tld()`: Returns a `@cookie.CookieDomain` policy that dynamically computes the registrable domain (eTLD+1) from the request's domain name; falls back to Host-Only when encountering a single-label domain, an IP, or a pure public suffix
- `fixed(domain)`: Validates that the input is a valid, non-public-suffix registrable domain; if valid, constructs a fixed `@cookie.CookieDomain`, otherwise raises `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Resolves the eTLD+1 for a normalized hostname (strips the port, trailing dot, and lowercases); returns `None` if the input is an IP, localhost, a pure public suffix, or syntactically invalid
