# hix/cookie/psl

Þensla á greiningu skráanlegra dæma og smákorta-dæmisstefnu, byggð á lista yfir almennt eftirstönd.

Sjálfvirkt fjarlægir fleiri fjölstaða almennt eftirstönd með innbyggðum reglunafærum og athugar port og ólögleg merki; veitir [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) sjálfvirkri smákorta-deilingu á milli undirdæma með `CookieDomain` stefnu.

## Notadæmi

Flyt inn í `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Sjálfvirkt útvinna skráanlegt dæmi beiðnar og deila smákortum tækis:

```moonbit
// Sjálfvirkt setja Cookie Domain fyrir api.example.com.cn á example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Greina og staðla skráanlegt dæmi sérstaklega
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Skýringar á inntökum

- `auto_tld()`: Skilar `@cookie.CookieDomain` stefnu sem reiknar sjálfkrafa skráanlegt dæmi eTLD+1 út frá dæmi beiðnar, með afturkalli á Host-Only þegar dæmi með einu merki, IP-tölu eða hreint almennt eftirstönd kemur upp
- `fixed(domain)`: Staðla hvort inntak sé löglegt skráanlegt dæmi sem ekki er almennt eftirstönd; ef staðlað er, smíðir föst `@cookie.CookieDomain`, annars krefst `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Greinir eTLD+1 sem samsvarar staðlaðu þjónustunafni (fjarlægir port, loka-punkt og breytir í lágstafa); skilar `None` ef inntakið er IP-tala, localhost, hreint almennt eftirstönd eða skynfræðilega ólöglegt
