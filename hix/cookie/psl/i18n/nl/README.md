# hix/cookie/psl

Resolutie van registreerbare domeinen en uitbreiding van het Cookie-domeinbeleid op basis van de lijst met gemeenschappelijke suffixen.

Op basis van een ingebouwde regelbibliotheek worden meerlaagse gemeenschappelijke suffixen verwijderd en worden poorten en ongeldige tekens gevalideerd. Hiermee wordt voor [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) een `CookieDomain`-beleid geleverd dat cookies automatisch over subdomeinen heen deelt.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Extraheer automatisch het registreerbare domein van het verzoek en deel de apparaatcookie:

```moonbit
// Stel de Cookie Domain van api.example.com.cn automatisch in op example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Analyseer en valideer het registreerbare domein afzonderlijk
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Interfacebeschrijving

- `auto_tld()`: retourneert een `@cookie.CookieDomain`-beleid dat dynamisch het eTLD+1 van het verzoeksdomein berekent. Bij domeinen met één label, IP-adressen of louter gemeenschappelijke suffixen wordt teruggevallen op Host-Only
- `fixed(domain)`: valideert of de invoer een legitiem registreerbaar domein is dat geen gemeenschappelijk suffix is. Indien goedgekeurd, wordt een vaste `@cookie.CookieDomain` aangemaakt; anders wordt `@cookie.CookieError::BadDomain` gegenereerd
- `registrable_domain(host)`: analyseert het eTLD+1 van de genormaliseerde hostnaam (poort en eventuele punt aan het einde verwijderd en omgezet naar kleine letters). Als de invoer een IP-adres, localhost, louter gemeenschappelijk suffix of een ongeldige syntaxis is, wordt `None` geretourneerd
