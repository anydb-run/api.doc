# hix/cookie/psl

Հանրային հետածկերի ցանկի հիման վրա գրանցվող տիրույթների վերլուծություն և Cookie-ի տիրույթի քաղաքականության ընդլայնում։

Ներկառուցված կանոնների գրադարանի հիման վրա հեռացնում է բազմաստիճան հանրային հետծկերը և ստուգում պորտերն ու անվավեր նիշերը՝ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie)-ի համար ապահովելով ենթատիրույթների միջև Cookie-երի ավտոմատ կիսման `CookieDomain` քաղաքականություն։

## Օգտագործման օրինակ

`moon.pkg`-ում ներմուծել՝

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

Ավտոմատորեն քաղել հարցման գրանցվող տիրույթը և կիսվել սարքի Cookie-ով՝

```moonbit
// Ավտոմատորեն սահմանել api.example.com.cn-ի Cookie Domain-ը՝ example.com.cn
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// Առանձին վերլուծել և ստուգել գրանցվող տիրույթը
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## Միջերեսի նկարագրություն

- `auto_tld()`․ վերադարձնում է հարցման տիրույթի հիման վրա դինամիկորեն հաշվարկված գրանցվող տիրույթի eTLD+1-ի համար `@cookie.CookieDomain` քաղաքականությունը, մեկ պիտակով տիրույթի, IP-ի կամ զուտ հանրային հետծկի դեպքում վերադառնում է Host-Only-ին
- `fixed(domain)`․ ստուգում է, թե մուտքագրված արժեքը օրինական և ոչ հանրային հետծկով գրանցվող տիրույթ է, թե ոչ, հաջողության դեպքում ստեղծում է ֆիքսված `@cookie.CookieDomain`, հակառակ դեպքում նետում է `@cookie.CookieError::BadDomain`
- `registrable_domain(host)`․ վերլուծում է ստանդարտացված հոստի (հեռացված պորտը, վերջի կետը և փոխարկված փոքրատառերով) համապատասխան eTLD+1-ը, եթե մուտքագրված արժեքը IP է, localhost, զուտ հանրային հետծկ կամ ունի անվավեր սինտաքս, վերադարձնում է `None`
