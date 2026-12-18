# hix/cookie/psl

Parsing av registrerbare domenenamn basert på offentleg suffixliste og utviding av Cookie-domene-strategi.

Fjernar fleirledds offentlege suffixar basert på eit innebygd regellag og validerer portar og ugyldige teikn. Gjev [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ein `CookieDomain`-strategi for automatisk deling av informasjonskapslar på tvers av subdomene.

## Brukardøme

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Trekk ut det registrerbare domenenamnet i førespurnaden automatisk og del informasjonskapslar på tvers av einingar:

```moonbit
// Set Cookie Domain for api.example.com.cn automatisk til example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Parsar og validerer det registrerbare domenenamnet separat
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Grensesnittskildring

- `auto_tld()`: Returnerer ein `@cookie.CookieDomain`-strategi som dynamisk reknar ut eTLD+1 for det registrerbare domenenamnet ut frå domenenamnet i førespurnaden. Ved eittledds domenenamn, IP-adresser eller reine offentlege suffixar går han tilbake til Host-Only.
- `fixed(domain)`: Validerer om inndataet er eit gyldig, ikkje-offentleg registrerbart domenenamn. Dersom det er det, opprettar han ein fast `@cookie.CookieDomain`; elles kastar han `@cookie.CookieError::BadDomain`.
- `registrable_domain(host)`: Parsar eTLD+1 for det standardiserte vertsnamnet (utan port, punktum på slutten og med alle bokstavar i småbokstavar). Dersom inndataet er ein IP-adresse, localhost, eit reint offentleg suffix eller syntaktisk ugyldig, returnerer han `None`.
