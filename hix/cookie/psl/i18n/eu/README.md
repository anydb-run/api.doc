# hix/cookie/psl

Sufixo publikoen zerrendan oinarritutako domeinu erregistragarrien analisia eta Cookie domeinu-politika hedapena.

Barneko arau-bibliotekan oinarrituta, maila anitzeko sufixo publikoak kentzen ditu eta atakak eta karaktere bidegabeak egiaztatzen ditu, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) modulurako azpidomeinen artean Cookieak automatikoki partekatzeko `CookieDomain` politika eskainiz.

## Erabilera-adibidea

`moon.pkg` fitxategian inportatu:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Eskaeraren domeinu erregistragarria automatikoki atera eta gailuaren Cookieak partekatu:

```moonbit
// api.example.com.cn domeinuaren Cookie Domain balioa automatikoki example.com.cn izendatzen du
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Domeinu erregistragarria bereizita analizatu eta egiaztatu
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Interfazearen deskribapena

- `auto_tld()`: eskaeraren domeinuan oinarrituta dinamikoki kalkulatutako eTLD+1 domeinu erregistragarria itzultzen duen `@cookie.CookieDomain` politika ematen du; etiketa bakarreko domeinua, IP helbidea edo sufixo publiko hutsa denean, Host-Only modura itzultzen da
- `fixed(domain)`: sartutako balioa domeinu erregistragarri legezkoa den eta sufixo publikoa ez dena egiaztatzen du; baliozkoa bada, `@cookie.CookieDomain` finko bat sortzen du; bestela, `@cookie.CookieError::BadDomain` salbuespena jaurten du
- `registrable_domain(host)`: etxepizitza normalizatutakoaren (ataka eta amaierako puntuak kenduta, txiki bihurtuta) eTLD+1 balioa analizatzen du; sarrera IP helbidea, localhost, sufixo publiko hutsa edo sintaxi bidegabea bada, `None` itzultzen du
