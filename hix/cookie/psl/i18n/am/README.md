# hix/cookie/psl

በጋራ የመጨረሻ ስሞች ዝርዝር ላይ የተመሠረተ የመመዝገብ የሚችሉ ዶሜይኖችን መተርጎም እና የኩኪ ዶሜይን ፖሊሲ ማስፋት።

በውስጥ የተገነባውን የመስፈርቶች ስብስብ በመጠቀም ባለብዙ ደረጃ የጋራ የመጨረሻ ስሞችን ማስወገድ፣ ፖርትን እና ሕገወጥ ፊደላትን ማረጋገጥ፣ እንዲሁም ለ [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ከብዙ ንዑስ ዶሜይኖች አቋራጭ በራሱ የኩኪን የሚያጋራ `CookieDomain` ፖሊሲ መስጠት።

## የመጠቀም ምሳሌ

በ `moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

የጥያቄውን መመዝገብ የሚችለውን ዶሜይን በራሱ አውጥቶ የመሣሪያውን ኩኪ ያጋራ፦

```moonbit
// የ api.example.com.cn የኩኪ ዶሜይንን በራሱ example.com.cn ያደርጋል
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// መመዝገብ የሚችለውን ዶሜይን በተናጠል ይተርጉም እና ያረጋግጡ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## የኢንተርፌስ ማብራሪያ

- `auto_tld()`：በጥያቄው ዶሜይን መሠረት በዳይናሚክ ሁኔታ የተሰላውን መመዝገብ የሚችለውን ዶሜይን eTLD+1 የሚወክለውን `@cookie.CookieDomain` ፖሊሲ ይመልሳል፤ አንድ ምልክት ብቻ ያለው ዶሜይን፣ IP ወይም ንጹሕ የጋራ የመጨረሻ ስም ሲገኝ ወደ Host-Only ይመለሳል
- `fixed(domain)`：የተሰጠው ግብዓት ሕጋዊ እና የጋራ የመጨረሻ ስም ያልሆነ መመዝገብ የሚችለው ዶሜይን መሆኑን ያረጋግጣል፤ ከተረጋገጠ በኋላ ቋሚ `@cookie.CookieDomain`ን ይፈጥራል፣ አለበለዚያ `@cookie.CookieError::BadDomain`ን ይለቃል
- `registrable_domain(host)`：የተደነገገውን የሆስት ስም (ፖርትን፣ የመጨረሻ ነጥብን አስወግዶ እና ወደ ታናሽ ፊደላት በመቀየር) የሚወክለውን eTLD+1 ይተርጉማል፤ ግብዓቱ IP፣ localhost፣ ንጹሕ የጋራ የመጨረሻ ስም ወይም ሕገወጥ ስልት ከሆነ `None` ይመልሳል
