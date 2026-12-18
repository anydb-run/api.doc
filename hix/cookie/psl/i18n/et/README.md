# hix/cookie/psl

Registreeritavate domeenide lahendamine avalike järelnimekirjade põhjal ja küpsiste domeenipoliitika laiendus.

Eemaldab sisseehitatud reeglite baasil mitmetasemelised avalikud järelnimed ning kontrollib sadamat ja ebaseaduslikke tähemärke, pakkudes [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) jaoks alamdomeenide vahel küpsiste automaatsel jagamisel `CookieDomain`-poliitikat.

## Kasutusnäide

Import `moon.pkg`-is:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Ekstrahdib automaatselt päringu registreeritava domeeni ja jagab seadme küpsise:

```moonbit
// Seadistab automaatselt api.example.com.cn küpsiste domeeni väärtuseks example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Lahendab ja kontrollib registreeritavat domeeni eraldi
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Liidese kirjeldus

- `auto_tld()`: tagastab päringu domeeni põhjal dünaamiliselt arvutatud registreeritava domeeni eTLD+1 jaoks `@cookie.CookieDomain`-poliitika; ühetäheliste domeenide, IP-aadresside või puhtalt avalike järelnimede korral tagastab Host-Only.
- `fixed(domain)`: kontrollib, kas sisend on seaduslik registreeritav domeen, mis ei ole avalik järelnimi; edukuse korral loob kindla `@cookie.CookieDomain`-i, vastasel juhul viskab `@cookie.CookieError::BadDomain`.
- `registrable_domain(host)`: lahendab normaliseeritud hostinime (eemaldab sadama, lõppu punkti ja teisendab väikesteks tähtedeks) vastava eTLD+1; kui sisend on IP-aadress, localhost, puhas avalik järelnimi või süntaksilt vigane, tagastab `None`.
