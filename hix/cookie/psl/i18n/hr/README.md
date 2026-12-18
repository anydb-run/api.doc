# hix/cookie/psl

Rješavanje registrabilnih domena na temelju popisa javnih sufiksa i proširenje politike domena za kolačiće.

Na temelju ugrađene biblioteke pravila uklanja višestruke javne sufikse te provjerava portove i nezakonite znakove, a za [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) osigurava politiku `CookieDomain` za automatsko dijeljenje kolačića među poddomenama.

## Primjer uporabe

Uključite u `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automatski izdvaja registrabilnu domenu iz zahtjeva i dijeli kolačiće uređaja:

```moonbit
// Automatski postavlja Cookie Domain za api.example.com.cn na example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Samostalno rješava i provjerava registrabilnu domenu
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Opis sučelja

- `auto_tld()`: vraća politiku `@cookie.CookieDomain` koja dinamički izračunava registrabilnu domenu eTLD+1 na temelju domene iz zahtjeva; kod jednokomponentnih domena, IP adresa ili čistih javnih sufiksa prebacuje se na Host-Only
- `fixed(domain)`: provjerava je li ulazna vrijednost valjana registrabilna domena koja nije javni sufiks; ako je valjana, izrađuje fiksnu politiku `@cookie.CookieDomain`, u suprotnom baca `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: rješava eTLD+1 za normalizirano nazivlje domaćina (nakon uklanjanja porta, završne točke i pretvaranja u male slove); ako je ulaz IP adresa, localhost, čisti javni sufiks ili sintaktički nevaljan, vraća `None`
