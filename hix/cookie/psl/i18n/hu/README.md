# hix/cookie/psl

A nyilvános utótaglistán alapuló regisztrálható doménmeghatározás és cookie-domén-stratégia-bővítés.

A beépített szabálytár alapján levágja a több szintű nyilvános utótagokat, és ellenőrzi a portokat valamint az érvénytelen karaktereket; a [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) esetén aldomaineken át történő automatikus cookie-megosztást biztosít a `CookieDomain` stratégia révén.

## Használati példa

Beimportálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automatikus regisztrálható doménkinyerés a kérésből és eszköz-sütik megosztása:

```moonbit
// Az api.example.com.cn cookie-doménját automatikusan example.com.cn-re állítja
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Regisztrálható domén kielejtése és érvényesítése külön
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Interfészleírás

- `auto_tld()`: A kérés doménje alapján dinamikusan kiszámított regisztrálható domén (eTLD+1) `@cookie.CookieDomain` stratégiáját adja vissza; egy címkés domén, IP-cím vagy tiszta nyilvános utótag esetén Host-Only-re esik vissza
- `fixed(domain)`: Ellenőrzi, hogy a bemenet érvényes, nem nyilvános utótagú regisztrálható domén-e; sikeres érvényesítés esetén rögzített `@cookie.CookieDomain`-t hoz létre, egyébként `@cookie.CookieError::BadDomain` hibát dob
- `registrable_domain(host)`: A normalizált (portot és zárópontot eltávolított, kisbetűsre konvertált) gazdagépnévhez tartozó eTLD+1-et határozza meg; ha a bemenet IP-cím, localhost, tiszta nyilvános utótag, vagy szintaktikailag érvénytelen, akkor `None`-t ad vissza
