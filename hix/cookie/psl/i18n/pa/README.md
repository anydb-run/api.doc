# hix/cookie/psl

ਸਾਂਝੇ ਸਫਿਕਸ ਸੂਚੀ ਦੇ ਆਧਾਰ 'ਤੇ ਰਜਿਸਟਰਯੋਗ ਡੋਮੇਨ ਰੈਜ਼ੋਲਿਊਸ਼ਨ ਅਤੇ Cookie ਡੋਮੇਨ ਨੀਤੀ ਦਾ ਵਿਸਤਾਰ।

ਅੰਦਰੂਨੀ ਨਿਯਮ-ਪੁਸਤਕਾਲਾ ਦੇ ਆਧਾਰ 'ਤੇ ਬਹੁ-ਪੱਧਰੀ ਸਾਂਝੇ ਸਫਿਕਸਾਂ ਨੂੰ ਹਟਾਉਂਦਾ ਅਤੇ ਪੋਰਟ ਤੇ ਗੈਰ-ਕਾਨੂੰਨੀ ਅੱਖਰਾਂ ਦੀ ਜਾਂਚ ਕਰਦਾ ਹੈ, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ਲਈ ਕ੍ਰਾਸ-ਸਬਡੋਮੇਨ 'ਤੇ Cookie ਆਟੋਮੈਟਿਕ ਤੌਰ 'ਤੇ ਸਾਂਝਾ ਕਰਨ ਵਾਲੀ `CookieDomain` ਨੀਤੀ ਪ੍ਰਦਾਨ ਕਰਦਾ ਹੈ।

## ਵਰਤੋਂ ਦੀ ਉਦਾਹਰਨ

`moon.pkg` ਵਿੱਚ ਇਸ ਨੂੰ ਸ਼ਾਮਲ ਕਰੋ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

ਅਨੁਰੋਧ ਦਾ ਰਜਿਸਟਰਯੋਗ ਡੋਮੇਨ ਆਟੋਮੈਟਿਕ ਤੌਰ 'ਤੇ ਕੱਢੋ ਅਤੇ ਡਿਵਾਈਸ Cookie ਸਾਂਝਾ ਕਰੋ:

```moonbit
// api.example.com.cn ਦੇ Cookie Domain ਨੂੰ ਆਟੋਮੈਟਿਕ ਤੌਰ 'ਤੇ example.com.cn 'ਤੇ ਸੈੱਟ ਕਰੋ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ਰਜਿਸਟਰਯੋਗ ਡੋਮੇਨ ਨੂੰ ਵੱਖਰੇ ਤੌਰ 'ਤੇ ਰੈਜ਼ੋਲਵ ਅਤੇ ਜਾਂਚੋ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ਇੰਟਰਫੇਸ ਵੇਰਵਾ

- `auto_tld()`: ਅਨੁਰੋਧ ਡੋਮੇਨ ਦੇ ਆਧਾਰ 'ਤੇ ਗਤੀਸ਼ੀਲ ਤੌਰ 'ਤੇ ਗਣਨਾ ਕੀਤੇ ਰਜਿਸਟਰਯੋਗ ਡੋਮੇਨ eTLD+1 ਵਾਲੀ `@cookie.CookieDomain` ਨੀਤੀ ਵਾਪਸ ਕਰਦਾ ਹੈ; ਇਕ-ਟੈਗ ਡੋਮੇਨ, IP ਜਾਂ ਕੇਵਲ ਸਾਂਝੇ ਸਫਿਕਸ ਮਿਲਣ 'ਤੇ Host-Only 'ਤੇ ਵਾਪਸ ਆ ਜਾਂਦਾ ਹੈ
- `fixed(domain)`: ਜਾਂਚਦਾ ਹੈ ਕਿ ਇਨਪੁੱਟ ਇੱਕ ਕਾਨੂੰਨੀ ਅਤੇ ਗੈਰ-ਸਾਂਝੇ ਸਫਿਕਸ ਵਾਲਾ ਰਜਿਸਟਰਯੋਗ ਡੋਮੇਨ ਹੈ ਜਾਂ ਨਹੀਂ; ਪਾਸ ਹੋਣ 'ਤੇ ਇੱਕ ਸਥਿਰ `@cookie.CookieDomain` ਬਣਾਉਂਦਾ ਹੈ, ਨਹੀਂ ਤਾਂ `@cookie.CookieError::BadDomain` ਥ੍ਰੋ ਕਰਦਾ ਹੈ
- `registrable_domain(host)`: ਸਧਾਰਨੀਕ੍ਰਿਤ ਹੋਸਟਨਾਮ (ਪੋਰਟ, ਅੰਤ ਵਾਲਾ ਬਿੰਦੂ ਹਟਾ ਕੇ ਅਤੇ ਛੋਟੇ ਅੱਖਰਾਂ ਵਿੱਚ ਬਦਲ ਕੇ) ਨਾਲ ਸੰਬੰਧਿਤ eTLD+1 ਰੈਜ਼ੋਲਵ ਕਰਦਾ ਹੈ; ਜੇ ਇਨਪੁੱਟ IP, localhost, ਕੇਵਲ ਸਾਂਝਾ ਸਫਿਕਸ ਜਾਂ ਗਲਤ ਸਿੰਟੈਕਸ ਵਾਲਾ ਹੋਵੇ ਤਾਂ `None` ਵਾਪਸ ਕਰਦਾ ਹੈ
