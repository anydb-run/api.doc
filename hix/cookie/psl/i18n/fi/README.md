# hix/cookie/psl

Rekisteröitävien verkkotunnusten määrittäminen julkisen jälkeliiteluettelon perusteella sekä evästeiden verkkotunnusstrategian laajennus.

Sisäänrakennetun sääntökirjaston avulla poistetaan monitasoiset julkiset jälkeliitteet sekä tarkistetaan portit ja kielletyt merkit. Tarjoaa [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) -moduulille `CookieDomain`-strategian, joka jakaa evästeet automaattisesti aliverkkotunnusten välillä.

## Käyttöesimerkki

Tuonti `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Poimii pyynnön rekisteröitävän verkkotunnuksen automaattisesti ja jakaa laitteen evästeet:

```moonbit
// Asettaa automaattisesti api.example.com.cn -verkkotunnuksen Cookie Domain -arvoksi example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Määrittää ja tarkistaa rekisteröitävän verkkotunnuksen erikseen
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Rajapinnan kuvaus

- `auto_tld()`: Palauttaa pyynnön verkkotunnuksen perusteella dynaamisesti lasketun rekisteröitävän verkkotunnuksen eTLD+1 -mukaisen `@cookie.CookieDomain`-strategian. Yksittäistä tunnusta, IP-osoitetta tai pelkkää julkista jälkeliitettä kohdattaessa palautetaan Host-Only-tila
- `fixed(domain)`: Tarkistaa, onko syöte laillinen rekisteröitävä verkkotunnus, joka ei ole julkinen jälkeliite. Tarkistuksen onnistuessa muodostetaan kiinteä `@cookie.CookieDomain`, muussa tapauksessa heitetään `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Määrittää normalisoidusta isännästä (portti ja loppupiste poistettu sekä merkit muunnettu pieniksi) vastaavan eTLD+1:n. Jos syöte on IP-osoite, localhost, pelkkä julkinen jälkeliite tai syntaktisesti virheellinen, palautetaan `None`
