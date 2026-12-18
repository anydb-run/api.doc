# hix/cookie/psl

Rozlíšovanie registrovateľných domén na základe zoznamu verejných domén a rozšírenie stratégie domény pre súbory cookie.

Na základe vstavaného pravidlového archívu odoberá viacúrovňové verejné domény a overuje porty i neplatné znaky; pre [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) poskytuje stratégiu `CookieDomain` na automatické zdieľanie súborov cookie naprieč subdoménami.

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automaticky extrahuje registrovateľnú doménu z požiadavky a zdieľa cookies zariadenia:

```moonbit
// Automaticky nastaví Cookie Domain pre api.example.com.cn na example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Samostatne rozlíši a overí registrovateľnú doménu
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Popis rozhrania

- `auto_tld()`: Vráti stratégiu `@cookie.CookieDomain` s dynamicky vypočítanou registrovateľnou doménou eTLD+1 podľa domény v požiadavke; pri doméne s jednou značkou, IP adrese alebo čisto verejnej doméne prejde na Host-Only
- `fixed(domain)`: Overí, či je vstup platnou registrovateľnou doménou, ktorá nie je verejnou doménou; v prípade úspechu vytvorí pevnú hodnotu `@cookie.CookieDomain`, inak vyvolá `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Rozlíši eTLD+1 zodpovedajúcu normalizovanej názve hostiteľa (bez portu, koncového bodu a v malých písmenách); ak je vstup IP adresou, localhost, čisto verejnou doménou alebo má neplatnú syntax, vráti `None`
