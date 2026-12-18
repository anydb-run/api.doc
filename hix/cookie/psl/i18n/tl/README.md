# hix/cookie/psl

Pag-parse ng narehistrong domain batay sa pampublikong listahan ng suffix at pagpapalawak ng patakaran sa domain ng Cookie.

Batay sa built-in na rule library, inaalis nito ang mga multi-level na pampublikong suffix at sinusuri ang port at mga ilegal na karakter, na nagbibigay ng patakarang `CookieDomain` para sa [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) upang awtomatikong ibahagi ang Cookie sa iba't ibang subdomain.

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Awtomatikong kunin ang narehistrong domain ng request at ibahagi ang Cookie ng device:

```moonbit
// Awtomatikong itakda ang Cookie Domain ng api.example.com.cn sa example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// I-parse at i-validate nang hiwalay ang narehistrong domain
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Paliwanag sa interface

- `auto_tld()`: Nagbabalik ng patakarang `@cookie.CookieDomain` na dinamikong kinakalkula ang eTLD+1 ng narehistrong domain batay sa domain ng request; kung single-label na domain, IP, o purong pampublikong suffix ang matagpuan, babalik ito sa Host-Only
- `fixed(domain)`: Sinusuri kung ang input ay isang balido at hindi pampublikong suffix na narehistrong domain; kung pumasa, bubuo ito ng isang nakapirming `@cookie.CookieDomain`, kung hindi, maglalabas ito ng `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Ipinaparse ang eTLD+1 na tumutugma sa normalized na hostname (inaalis ang port, huling tuldok, at ginagawang lowercase); kung ang input ay IP, localhost, purong pampublikong suffix, o may ilegal na syntax, magbabalik ito ng `None`
