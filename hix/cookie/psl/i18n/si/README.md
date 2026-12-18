# hix/cookie/psl

සාමාන්‍ය පසුපෙළ ලැයිස්තුව මත පදනම් වූ ලියාපදිංචි කළ හැකි ඩොමේන් විශ්ලේෂණය සහ Cookie ඩොමේන් උපායමාර්ග ප්‍රසාරණය.

අභ්‍යන්තර නීති ගබඩාව මත පදනම් වී බහු-අදියරේ සාමාන්‍ය පසුපෙළ ඉවත් කර පෝට් සහ නීතිවිරෝධී අක්ෂර පරීක්ෂා කර, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) සඳහා උප-ඩොමේන් හරහා Cookie ස්වයංක්‍රීයව බෙදාගන්නා `CookieDomain` උපායමාර්ගය සපයයි.

## භාවිත උදාහරණය

`moon.pkg` තුළ ඇතුළත් කරන්න:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

අයදුම්පතේ ලියාපදිංචි කළ හැකි ඩොමේනය ස්වයංක්‍රීයව ව්‍යුත්පන්න කර උපාංග Cookie බෙදාගන්න:

```moonbit
// api.example.com.cn හි Cookie Domain ස්වයංක්‍රීයව example.com.cn ලෙස සකසයි
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ලියාපදිංචි කළ හැකි ඩොමේනය වෙන්ව විශ්ලේෂණය කර පරීක්ෂා කරයි
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## අතුරුමුහුණත් විස්තරය

- `auto_tld()`: අයදුම්පතේ ඩොමේනය අනුව ලියාපදිංචි කළ හැකි ඩොමේනය eTLD+1 ධාවිකව ගණනය කරන `@cookie.CookieDomain` උපායමාර්ගය ආපසු ලබා දෙයි; එක්-ලේබල් ඩොමේනයක්, IP එකක් හෝ පිරිසිදු සාමාන්‍ය පසුපෙළක් හමු වූ විට Host-Only වෙත ආපසු හැරෙයි
- `fixed(domain)`: ඇතුළත් කළ අගය නීත්‍යනුකූල සහ සාමාන්‍ය පසුපෙළ නොවන ලියාපදිංචි කළ හැකි ඩොමේනයක්දැයි පරීක්ෂා කරයි; පරීක්ෂාව සමත් වූ විට ස්ථිර `@cookie.CookieDomain` එකක් ගොඩනඟයි, එසේ නොවන්නේ නම් `@cookie.CookieError::BadDomain` දියත් කරයි
- `registrable_domain(host)`: ප්‍රමිතගත කළ ප්‍රධාන නාමයට (පෝට්, අවසාන ලකුණු ඉවත් කර පුංචි අක්ෂරව පරිවර්තනය කළ පසු) අනුරූප eTLD+1 විශ්ලේෂණය කරයි; ඇතුළත් කළ අගය IP එකක්, localhost එකක්, පිරිසිදු සාමාන්‍ය පසුපෙළක් හෝ ව්‍යාකරණය විදිහට අවලංගු නම් `None` ආපසු ලබා දෙයි
