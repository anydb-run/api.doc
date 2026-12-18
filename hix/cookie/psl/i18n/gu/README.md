# hix/cookie/psl

પબ્લિક સફિક્સ લિસ્ટ પર આધારિત નોંધણીયોગ્ય ડોમેન વિશ્લેષણ અને Cookie ડોમેન નીતિ વિસ્તાર.

અંતર્વિહિત નિયમ-ગ્રંથાલયથી બહુ-સ્તરના પબ્લિક સફિક્સ દૂર કરીને પોર્ટ અને અવલેવલિયમાન અક્ષરો ચકાસે, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) માટે સબડોમેન વચ્ચે Cookie નું સ્વચાલિત શેરિંગ કરતી `CookieDomain` નીતિ પૂરી પાડે.

## વપરાશ ઉદાહરણ

`moon.pkg` માં સામેલ કરો:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

રિક્વેસ્ટનો નોંધણીયોગ્ય ડોમેન સ્વચાલિત રીતે કાઢીને ડિવાઇસ Cookie શેર કરો:

```moonbit
// api.example.com.cn ની Cookie Domain ને સ્વચાલિત રીતે example.com.cn તરીકે સેટ કરે
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// નોંધણીયોગ્ય ડોમેનનું વ્યક્તિગત વિશ્લેષણ અને ચકાસણું
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ઇન્ટરફેસ વર્ણન

- `auto_tld()`: રિક્વેસ્ટ ડોમેન પ્રમાણે eTLD+1 (નોંધણીયોગ્ય ડોમેન) ગતિશીલ રીતે ગણતરી કરતી `@cookie.CookieDomain` નીતિ પરત કરે, એક-લેબલ ડોમેન, IP અથવા વાંચો પબ્લિક સફિક્સ મળવા પર Host-Only તરફ પાછો પડે
- `fixed(domain)`: ઇનપુટ વાજબી અને પબ્લિક સફિક્સ-રૂપરહિત નોંધણીયોગ્ય ડોમેન છે કે નહીં તે ચકાસે, પાસ થાય તો સ્થિર `@cookie.CookieDomain` બનાવે, અન્યથા `@cookie.CookieError::BadDomain` નાખે
- `registrable_domain(host)`: પ્રમાણિત હોસ્ટનેમ (પોર્ટ દૂર કરી, અંતિમ ટચકો દૂર કરી અને નાના અક્ષરોમાં ફેરવી) માટેનો eTLD+1 વિશ્લેષણ કરે; જો ઇનપુટ IP, localhost, વાંચો પબ્લિક સફિક્સ અથવા વ્યાકરણ-અવલેવલિયમાન હોય તો `None` પરત કરે
