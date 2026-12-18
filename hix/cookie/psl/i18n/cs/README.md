# hix/cookie/psl

Rozlišování registrovatelných domén na základě seznamu veřejných domén a rozšíření politiky domén pro soubory cookie.

Na základě vestavěné knihovny pravidel odebírá víceúrovňové veřejné domény a ověřuje porty i neplatné znaky; pro [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) poskytuje politiku `CookieDomain`, která automaticky sdílí soubory cookie mezi subdoménami.

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Automaticky extrahuje registrovatelnou doménu z požadavku a sdílí soubory cookie napříč zařízeními:

```moonbit
// Automaticky nastaví Cookie Domain pro api.example.com.cn na example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Samostatně rozliší a ověří registrovatelnou doménu
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Popis rozhraní

- `auto_tld()`: Vrací politiku `@cookie.CookieDomain` s eTLD+1, která se dynamicky vypočítává podle domény v požadavku; v případě jednodoménového názvu, IP adresy nebo čistě veřejné domény přechází na Host-Only
- `fixed(domain)`: Ověří, zda je vstup platnou registrovatelnou doménou, která není veřejnou doménou; pokud ano, vytvoří pevnou hodnotu `@cookie.CookieDomain`, jinak vyvolá `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Rozliší eTLD+1 odpovídající normalizovanému názvu hostitele (po odstranění portu a tečky na konci a převedení na malá písmena); pokud je vstup IP adresou, localhost, čistě veřejnou doménou nebo má neplatný tvar, vrátí `None`
