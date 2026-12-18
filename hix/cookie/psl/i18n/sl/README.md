# hix/cookie/psl

Razširitve razčlenjevanja registrabilnih domen in strategije doma piškotka na podlagi seznama skupnih zaključkov.

Na podlagi vgrajene knjižnice pravil odstrani večstopnjske skupne zaključke in preveri vrstice ter neveljavne znake; za [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) zagotovi strategijo `CookieDomain` za samodejno skupno uporabo piškotkov prek poddomen.

## Primer uporabe

Vnesi v `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Samodejno določi registrabilno domeno zahtevka in omogoči skupno uporabo piškotkov naprave:

```moonbit
// Samodejno postavi domensko ime piškotka za api.example.com.cn na example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Samostojno določi in preveri registrabilno domeno
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Opis vmesnika

- `auto_tld()`: vrne strategijo `@cookie.CookieDomain`, ki dinamično izračuna registrabilno domeno eTLD+1 glede na domeno zahtevka; v primeru enoznakovne domene, IP naslova ali čistega skupnega zaključka se povrne Host-Only
- `fixed(domain)`: preveri, ali je vhod veljavna registrabilna domena in ni skupni zaključek; če je, ustvari fiksno strategijo `@cookie.CookieDomain`, sicer sproži `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: določi eTLD+1 za normalizirano ime gostitelja (odstrani vrstico, končno piko in pretvori v male črke); če je vhod IP naslov, localhost, čist skupni zaključek ali sintaktično napačen, vrne `None`
