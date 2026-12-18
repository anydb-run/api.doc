# hix/cookie/psl

Extension för upplösning av registrerbart domän och Cookie-domänpolicy baserad på Public Suffix List.

Strippar flerleveljs public suffixes med inbyggd regelbas, validerar portar och ogiltiga tecken, samt tillhandahåller en `CookieDomain`-policy för automatisk Cookie-delning över underdomäner för [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie).

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extraherar automatiskt det registrerbarta domännamnet för begäran och delar enhets-Cookies:

```moonbit
// Sätter automatiskt Cookie Domain för api.example.com.cn till example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Separat upplösning och validering av registrerbart domännamn
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Gränssnitt

- `auto_tld()`: Returnerar en `@cookie.CookieDomain`-policy som dynamiskt beräknar det registrerbarta domännamnet (eTLD+1) utifrån begärans domän; faller tillbaka på Host-Only vid enskilt etikett-domän, IP eller ren public suffix
- `fixed(domain)`: Validerar om indata är ett giltigt registrerbart domännamn som inte är en public suffix; vid godkänd validering konstrueras en fast `@cookie.CookieDomain`, annars släpps `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Upplöser eTLD+1 för det normaliserade värdnamnet (port, slutt punkt borttagna och konverterat till gemener); returnerar `None` om indata är IP, localhost, ren public suffix eller syntaktiskt ogiltig
