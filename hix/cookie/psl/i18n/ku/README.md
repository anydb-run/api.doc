# hix/cookie/psl

Şîfrekirina navên qada ku dikarin bên qeydkirin û berfirehkirina stratejiya navê qada Cookie li ser bingeha lîsteya pêşgirên hevpar.

Bi bingeha pirtûkxaneya rêzikên hundirîn, pêşgirên hevpar ên pirastî rakirine û port û karakterên neqanûnî kontrol dike; ji bo [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) stratejiya `CookieDomain` pêşkêş dike ku Cookie li ser çend binqadan bi awayekî xweber parve bike.

## Mînaka bikaranînê

Di `moon.pkg` de binyêrin:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Navê qada ku dikare bê qeydkirin a daxwazê bi xweber derxin û Cookie-a amûrê parve bikin:

```moonbit
// Bi xweber Cookie Domain-a api.example.com.cn wekî example.com.cn saz dike
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Bi serê xwe navê qada ku dikare bê qeydkirin şîfre û kontrol dike
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Ravekirina înterfeysê

- `auto_tld()`：stratejiya `@cookie.CookieDomain` vedigere ku eTLD+1-a navê qada ku dikare bê qeydkirin li gorî navê qada daxwazê bi awayekî dînamîk hesab dike; dema ku navê qadek yek-etîketî, IP an tenê pêşgirek hevpar hebe, vedigere Host-Only
- `fixed(domain)`：kontrol dike ka têketin navê qadek qanûnî ye ku dikare bê qeydkirin û ne pêşgirek hevpar e; heke derbas bibe, `@cookie.CookieDomain`-eke sabît ava dike, wekî din `@cookie.CookieError::BadDomain` derdixe
- `registrable_domain(host)`：eTLD+1-a ku bi navê hostê standardkirî (port, xala dawî rakirin û veguhertina bi tîpên biçûk) re têkildar e şîfre dike; heke têketin IP, localhost, tenê pêşgirek hevpar an ji aliyê rêzimanî ve neqanûnî be, `None` vedigere
