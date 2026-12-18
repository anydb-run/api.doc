# hix/cookie/psl

Ontleding van registreerbare domeine op grond van die openbare sufikslys en uitbreiding van die koekiedomeinbeleid.

Stroop meervlakkige openbare sufikse op grond van 'n ingeboude reëlbiblioteek af, en verifieer poorte en ongeldige karakters; dit bied 'n `CookieDomain`-beleid vir [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) wat koekies outomaties oor subdomeine heen deel.

## Gebruiksvoorbeeld

Voer in by `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Onttrek outomaties die versoek se registreerbare domein en deel die toestel se koekie:

```moonbit
// Stel outomaties die Cookie Domain van api.example.com.cn op example.com.cn in
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Ontleed en verifieer die registreerbare domein afsonderlik
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Koppelvlakbeskrywing

- `auto_tld()`: gee 'n `@cookie.CookieDomain`-beleid terug wat die registreerbare domein eTLD+1 dinamies volgens die versoek se domein bereken; by 'n enkel-etiket-domein, IP of suiwer openbare sufiks val dit terug na Host-Only
- `fixed(domain)`: verifieer of die invoer 'n geldige registreerbare domein is wat nie 'n openbare sufiks is nie; na sukses word 'n vaste `@cookie.CookieDomain` geskep, anders word `@cookie.CookieError::BadDomain` gegooi
- `registrable_domain(host)`: ontleed die eTLD+1 wat ooreenstem met die genormaliseerde gasheernaam (verwyder poort en eindpunt, en skakel om na kleinletters); as die invoer 'n IP, localhost, suiwer openbare sufiks of ongeldige sintaksis is, word `None` teruggegee
