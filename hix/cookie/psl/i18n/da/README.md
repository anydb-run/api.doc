# hix/cookie/psl

Parsing af registrerbare domæner baseret på listen over offentlige suffikser samt udvidelse af Cookie-domænepolitikken.

Fjerner offentlige suffikser på flere niveauer baseret på et indbygget regelsæt samt validerer porte og ugyldige tegn. Giver [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) en `CookieDomain`-politik, der automatisk deler Cookies på tværs af subdomæner.

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Udtræk automatisk den registrerbare domæne fra anmodningen og del enhedens Cookie:

```moonbit
// Indstil automatisk Cookie Domain for api.example.com.cn til example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Pars og valider den registrerbare domæne separat
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Grænsefladebeskrivelse

- `auto_tld()`: Returnerer en `@cookie.CookieDomain`-politik, som dynamisk beregner eTLD+1 for den registrerbare domæne ud fra anmodningens domæne. Ved domæner med ét enkelt label, IP-adresser eller rene offentlige suffikser falder den tilbage på Host-Only
- `fixed(domain)`: Validerer, om indtastningen er en gyldig registrerbar domæne, der ikke er et offentligt suffiks. Hvis valideringen lykkes, oprettes en fast `@cookie.CookieDomain`; ellers udløses `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Finder eTLD+1 for det normaliserede værtsnavn (porte fjernes, eventuelt punktum til sidst fjernes, og alle tegn konverteres til små bogstaver). Hvis indtastningen er en IP-adresse, localhost, et rent offentligt suffiks eller syntaktisk ugyldig, returneres `None`
