# hix/cookie/psl

ئومۇمىي سۇففىكسلار تىزىملىكىگە ئاساسلانغان تىزىمغا ئالدۇرغىلى بولىدىغان دومېنلارنى تەھلىل قىلىش ۋە Cookie دومېن سىياسىتىنى كېڭەيتىش.

ئىچكى قۇرۇلغان قائىدە ئامبىرىغا ئاساسەن كۆپ قاتلاملىق ئومۇمىي سۇففىكسلارنى ئايرىۋېتىپ، پورت ۋە ياساق بەلگىلەرنى تەكشۈرىدۇ ھەمدە [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ئۈچۈن تارماق دومېنلار ئارىسىدا Cookie نى ئاپتوماتىك ھەمبەھىرلەيدىغان `CookieDomain` سىياسىتىنى تەمىنلەيدۇ.

## ئىشلىتىش مىسالى

`moon.pkg` غا كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

سوراشنىڭ تىزىمغا ئالدۇرغىلى بولىدىغان دومېنىنى ئاپتوماتىك ئايرىپ، ئۈسكۈنىنىڭ Cookieسنى ھەمبەھىرلەيدۇ:

```moonbit
// api.example.com.cn نىڭ Cookie Domainىنى ئاپتوماتىك ھالدا example.com.cn قىلىپ بەلگىلەيدۇ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// تىزىمغا ئالدۇرغىلى بولىدىغان دومېننى ئايرىم تەھلىل قىلىپ ۋە تەكشۈرىدۇ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ئارايۈز چۈشەندۈرۈشى

- `auto_tld()`：سوراش دومېنىغا ئاساسەن تىزىمغا ئالدۇرغىلى بولىدىغان دومېن eTLD+1نى دىنامىكىلىق ھېسابلاپ، `@cookie.CookieDomain` سىياسىتىنى قايتۇرىدۇ؛ بىرلا بەلگىلىك دومېن، IP ياكى ساپ ئومۇمىي سۇففىكسقا يولۇققاندا Host-Onlyغا قايتىدۇ
- `fixed(domain)`：كىرگۈزۈلگەن قىممەتنىڭ قانۇنلۇق ۋە ئومۇمىي سۇففىكس بولمىغان تىزىمغا ئالدۇرغىلى بولىدىغان دومېن ئىكەنلىكىنى تەكشۈرىدۇ؛ مۇۋەپپەقىيەتلىك بولسا مۇقىم `@cookie.CookieDomain` نى قۇراشتۇرىدۇ، بولمىسا `@cookie.CookieError::BadDomain` نى چىقىرىدۇ
- `registrable_domain(host)`：ستاندارتلاشتۇرۇلغان ئاساسىي نامنىڭ (پورت ۋە ئاخىرقى نۇقتا ئېلىۋېتىلىپ، كىچىك ھەرپكە ئايلاندۇرۇلغان) ماس كېلىدىغان eTLD+1نى تەھلىل قىلىدۇ؛ كىرگۈزۈلگەن قىممەت IP، localhost، ساپ ئومۇمىي سۇففىكس ياكى گرامماتىكىسى خاتا بولسا `None` قايتۇرىدۇ
