# hix/cookie/psl

Uchanganuzi wa maeneo yanayoweza kusanifiwa kwa kutumia Orodha ya Viendelezi vya Pamoja na upanuzi wa sera ya eneo la Cookie.

Kwa kutumia hifadhi ya kanuni zilizojengewa ndani, huondoa viendelezi vya pamoja vya viwango kadhaa na kuthibitisha bandari pamoja na herufi zisizokubalika, huku ikitoa sera ya `CookieDomain` ya [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) inayoweza kushiriki Cookie kiotomatiki katika maeneo madogo yote.

## Mfano wa Matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Chuja kiotomatiki eneo linaloweza kusanifiwa kutoka ombi na kushiriki Cookie ya kifaa:

```moonbit
// Weka kiotomatiki eneo la Cookie ya api.example.com.cn kuwa example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Changanua na kuthibitisha eneo linaloweza kusanifiwa pekee
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Maelezo ya Kiolesura

- `auto_tld()`: Hurudisha sera ya `@cookie.CookieDomain` inayokokotoa kiotomatiki eTLD+1 ya eneo linaloweza kusanifiwa kulingana na eneo la ombi; iwapo ni eneo lenye lebo moja, anwani ya IP au kiendelezi cha pamoja pekee, hurudi kwenye Host-Only
- `fixed(domain)`: Huthibitisha kama ingizo ni eneo halali na linaloweza kusanifiwa ambalo si kiendelezi cha pamoja; ikiwa halali, huunda `@cookie.CookieDomain` thabiti, vinginevyo hutoa `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`: Huchanganua eTLD+1 inayolingana na jina la host lililosanifiwa (kwa kuondoa bandari, nukta ya mwisho na kubadilisha kuwa herufi ndogo); iwapo ingizo ni IP, localhost, kiendelezi cha pamoja pekee au lina hitilafu ya kimfumo, hurudisha `None`
