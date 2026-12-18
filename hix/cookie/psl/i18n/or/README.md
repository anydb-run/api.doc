# hix/cookie/psl

ସାର୍ବଜନୀନ ସଫିକ୍ସ ତାଲିକା ଆଧାରିତ ପଞ୍ଜୀକରଣଯୋଗ୍ୟ ଡୋମେନ୍ ବିଶ୍ଳେଷଣ ଓ Cookie ଡୋମେନ୍ ନୀତି ବିସ୍ତାର।

ଅନ୍ତର୍ନିହିତ ନିୟମ କୋଷ ଆଧାରିତ ବହୁସ୍ତରୀୟ ସାର୍ବଜନୀନ ସଫିକ୍ସଗୁଡ଼ିକୁ ଅପସାରଣ କରି ପୋର୍ଟ ଓ ଅବୈଧ ଅକ୍ଷର ଯାଞ୍ଚ କରି, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) ପାଇଁ ଉପ-ଡୋମେନ୍ ମଧ୍ୟରେ Cookie ସ୍ୱୟଂଚାଳିତ ଭାବେ ସେୟାର୍ କରିବାର `CookieDomain` ନୀତି ପ୍ରଦାନ କରେ।

## ବ୍ୟବହାର ଉଦାହରଣ

`moon.pkg` ରେ ଅନ୍ତର୍ଭୁକ୍ତ କରନ୍ତୁ:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

ଅନୁରୋଧର ପଞ୍ଜୀକରଣଯୋଗ୍ୟ ଡୋମେନ୍‌କୁ ସ୍ୱୟଂଚାଳିତ ଭାବେ ବାହାର କରି ଡିଭାଇସ୍ Cookie ସେୟାର୍ କରନ୍ତୁ:

```moonbit
// api.example.com.cn ର Cookie Domain‌କୁ ସ୍ୱୟଂଚାଳିତ ଭାବେ example.com.cn କରି ସେଟ୍ କରେ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// ପଞ୍ଜୀକରଣଯୋଗ୍ୟ ଡୋମେନ୍‌କୁ ଅଲଗା ଭାବେ ବିଶ୍ଳେଷଣ ଓ ଯାଞ୍ଚ କରେ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## ଇଣ୍ଟରଫେସ୍ ବିବରଣୀ

- `auto_tld()`: ଅନୁରୋଧ ଡୋମେନ୍ ଅନୁସାରେ ପଞ୍ଜୀକରଣଯୋଗ୍ୟ ଡୋମେନ୍ eTLD+1କୁ ଗତିଶୀଳ ଭାବେ ଗଣନା କରୁଥିବା `@cookie.CookieDomain` ନୀତି ଫେରାଏ; ଏକକ-ଲେବଲ୍ ଡୋମେନ୍, IP କିମ୍ବା କେବଳ ସାର୍ବଜନୀନ ସଫିକ୍ସ ମିଳିଲେ Host-Only କୁ ଫେରିଯାଏ
- `fixed(domain)`: ଇନ୍‌ପୁଟ୍‌ଟି ବୈଧ ଓ ସାର୍ବଜନୀନ ସଫିକ୍ସ ନୁହେଁ ଥିବା ପଞ୍ଜୀକରଣଯୋଗ୍ୟ ଡୋମେନ୍ କି ନୁହେଁ ତାହା ଯାଞ୍ଚ କରେ; ଯାଞ୍ଚ ଉତ୍ତୀର୍ଣ୍ଣ ହେଲେ ସ୍ଥିର `@cookie.CookieDomain` ତିଆରି କରେ, ନଚେତ୍ `@cookie.CookieError::BadDomain` ପ୍ରକାଶ କରେ
- `registrable_domain(host)`: ମାନକୀକୃତ ହୋଷ୍ଟନାମ୍ (ପୋର୍ଟ, ଶେଷର ଡଟ୍ ଅପସାରଣ କରି ଛୋଟ ଅକ୍ଷରକୁ ରୂପାନ୍ତର) ପାଇଁ ଥିବା eTLD+1କୁ ବିଶ୍ଳେଷଣ କରେ; ଯଦି ଇନ୍‌ପୁଟ୍ IP, localhost, କେବଳ ସାର୍ବଜନୀନ ସଫିକ୍ସ କିମ୍ବା ବାକ୍ୟବିନ୍ୟାସଗତ ଭାବେ ଅବୈଧ ହୁଏ, ତେବେ `None` ଫେରାଏ
