# hix/cookie/psl

Mion-sgrùdadh air fearainnean a ghabhas clàradh stèidhichte air Liosta nam Pìosan-Fhuaimnean Coitcheann agus leudachadh air poileasaidh domhainn Cookie.

Stèidhichte air leabharlann riaghailtean togte, a' toirt air falbh pìosan-fhuaimnean coitcheann ioma-ìre agus a' dearbhadh portan is caractaran mì-laghail, a' toirt poileasaidh `CookieDomain` do [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) a cho-roinneas Cookie gu fèin-obrachail thar fo-dhomhainnean.

## Eisimpleir cleachdaidh

Cuir a-steach ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Tarraing gu fèin-obrachail am fearann a ghabhas clàradh bhon iarrtas agus co-roinn Cookie an inneil:

```moonbit
// Suidhich gu fèin-obrachail Cookie Domain api.example.com.cn gu example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Mion-sgrùdadh agus dearbhadh fa leth air an fhearann a ghabhas clàradh
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Mìneachadh nan eadar-aghaidhean

- `auto_tld()`: A' tilleadh poileasaidh `@cookie.CookieDomain` airson eTLD+1 a' fhearainn a ghabhas clàradh, air a chunntadh gu dinimigeach a rèir domhainn an iarrtais; ma thachras domhainn le aon leubail, seòladh IP no dìreach pìos-fhuaimneach coitcheann, thèid tilleadh gu Host-Only
- `fixed(domain)`: A' dearbhadh a bheil an t-ionnsgall dligheach is nach e pìos-fhuaimneach coitcheann e; ma gheibh e dearbhadh, cruthaichidh e `@cookie.CookieDomain` stèidhichte, air neo cuiridh e `@cookie.CookieError::BadDomain` air bhog
- `registrable_domain(host)`: A' mion-sgrùdadh eTLD+1 a fhreagras ri ainm-òsaidair caighdeanaichte (gun phort, gun phuing mu dheireadh agus ann am beag-letraichean); ma tha an t-ionnsgall na IP, localhost, dìreach pìos-fhuaimneach coitcheann no mì-laghail a thaobh sintacs, tilleadh `None`
