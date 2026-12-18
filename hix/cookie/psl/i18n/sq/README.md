# hix/cookie/psl

Analizimi i emrave të regjistrueshëm bazuar në Listën e Prapashtesave të Përbashkëta dhe zgjerimi i politikës së emrit të domenit për Cookie.

Ndalimi i prapashtesave të përbashkëta me shumë nivele bazuar në bibliotekën e integruar të rregullave dhe verifikimi i portave e të karaktereve të paligjshme, duke ofruar politikën `CookieDomain` për ndarjen automatike të Cookie-ve ndërmjet nëndomeneve për [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Shembull përdorimi

Importoni në `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Nxirrni automatikisht emrin e regjistrueshëm të kërkesës dhe ndani Cookie-t e pajisjes:

```moonbit
// Vendos automatikisht Cookie Domain për api.example.com.cn në example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analizon dhe verifikon veçmas emrin e regjistrueshëm
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Përshkrimi i ndërfaqes

- `auto_tld()`: Kthen politikën `@cookie.CookieDomain` për eTLD+1, e llogaritur dinamikisht sipas emrit të kërkesës; kur has një domen me një etiketë vetëm, një adresë IP ose vetëm një prapashtesë të përbashkët, kthehet te Host-Only
- `fixed(domain)`: Verifikon nëse hyrja është një emër i regjistrueshëm i ligjshëm dhe jo një prapashtesë e përbashkët; nëse kalon, krijon një `@cookie.CookieDomain` të fiksuar, ndryshe hedh `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Analizon eTLD+1-n e emrit të normalizuar të hostit (pa port, pa pikën përfundimtare dhe me shkronja të vogla); nëse hyrja është adresë IP, localhost, vetëm një prapashtesë e përbashkët ose me sintaksë të pavlefshme, kthen `None`
