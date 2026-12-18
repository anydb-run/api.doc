# hix/cookie/psl

Ehangu dadansoddi parthau gofrestadwy ar sail rhestr ôlrau cyffredin a pholisi parth Cwcis.

Tynnir ôlrau cyffredin aml-lefel ar sail y gronfa reolau fewnol a gwiriadir porthladdoedd a chymeriadau anghyfreithlon, gan ddarparu polisi `CookieDomain` i [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) sy'n rhannu Cwcis yn awtomatig ar draws isbarthau.

## Enghraifft defnydd

Yn `moon.pkg`, mewnbynnwch:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Tynnwch y parth gofrestadwy o'r cais yn awtomatig a rhannwch Gwcis y dyfais:

```moonbit
// Gosodwch parth Cwcis api.example.com.cn yn awtomatig i example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Dadansoddwch a gwiriwch y parth gofrestadwy ar wahân
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Disgrifiad o'r rhyngwyneb

- `auto_tld()`: Dychwelir polisi `@cookie.CookieDomain` sy'n cyfrifo eTLD+1 y parth gofrestadwy yn ddeinamig ar sail parth y cais; os yw'n barth un label, IP neu ôlra cyffredin pur, mae'n dychwelyd i Host-Only
- `fixed(domain)`: Gwirio a yw'r mewnbwn yn barth gofrestadwy cyfreithiol nad yw'n ôlra cyffredin; os yw'n gyfreithlon, creir `@cookie.CookieDomain` sefydlog, fel arall taflir `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Dadansoddwch eTLD+1 sy'n cyfateb i'r enw gwestei safonol (gan dynnu porthladdoedd, y pwynt olaf a'i drawsnewid i lythrennau bach); os yw'r mewnbwn yn IP, localhost, ôlra cyffredin pur neu'n anghyfreithlon yn unol â'r gramadeg, dychwelir `None`
