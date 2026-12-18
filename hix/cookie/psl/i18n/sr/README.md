# hix/cookie/psl

Proširenje za rešavanje registrabilnih domena na osnovu liste javnih sufiksa i Cookie politike domena.

Uklanjanje višeslojnih javnih sufiksa pomoću ugrađene baze pravila uz validaciju portova i nevažećih karaktera; pruža `CookieDomain` politiku za automatsko deljenje Cookie-ova preko poddomena u [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Primer upotrebe

Uvoz u `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automatsko izdvajanje registrabilnog domena iz zahteva i deljenje Cookie-ova uređaja:

```moonbit
// Automatski postavi Cookie Domain za api.example.com.cn na example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Samostalno rešavanje i validacija registrabilnog domena
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Opis interfejsa

- `auto_tld()`: vraća `@cookie.CookieDomain` politiku koja dinamički izračunava registrabilni domen eTLD+1 na osnovu domena zahteva; za jednodelne domene, IP adrese ili čiste javne sufikse nazaduje na Host-Only
- `fixed(domain)`: validira da li je unos validan registrabilni domen (ne javni sufiks); po uspehu kreira fiksni `@cookie.CookieDomain`, u suprotnom baca `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: rešava eTLD+1 za normalizovani naziv domaćina (uklanjanje porta, završne tačke i prevođenje u mala slova); vraća `None` ako je unos IP, localhost, čist javni sufiks ili sintaksno nevažeć
