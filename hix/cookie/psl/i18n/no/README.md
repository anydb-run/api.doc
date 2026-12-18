# hix/cookie/psl

Parsing av registrerbare domener basert på listen over offentlige suffikser, samt utvidelse av cookie-domene-policy.

Fjerner offentlige suffikser på flere nivåer basert på et innebygd regelbibliotek og validerer porter og ugyldige tegn. Gir [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) en `CookieDomain`-policy for automatisk cookie-deling på tvers av subdomener.

## Bruksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Trekker automatisk ut det registrerbare domenet i forespørselen og deler enhetscookie:

```moonbit
// Setter automatisk Cookie Domain for api.example.com.cn til example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Parser og validerer det registrerbare domenet separat
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Grensesnittbeskrivelse

- `auto_tld()`: Returnerer en `@cookie.CookieDomain`-policy som dynamisk beregner eTLD+1 basert på forespørselsdomenet. Ved enkeltlagsdomener, IP-adresser eller rene offentlige suffikser faller den tilbake til Host-Only
- `fixed(domain)`: Validerer om inndataet er et gyldig registrerbart domene som ikke er et offentlig suffiks. Består det valideringen, opprettes en fast `@cookie.CookieDomain`, ellers kastes `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Parser eTLD+1 for det normaliserte vertsnavnet (port og eventuelt punktum i slutten fjernes, navnet konverteres til små bokstaver). Hvis inndataet er en IP-adresse, localhost, et rent offentlig suffiks eller syntaktisk ugyldig, returneres `None`
