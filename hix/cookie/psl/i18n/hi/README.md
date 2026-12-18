# hix/cookie/psl

सार्वजनिक प्रत्यय सूची पर आधारित पंजीकरण-योग्य डोमेन रिज़ॉल्यूशन और Cookie डोमेन नीति विस्तार।

अंतर्निर्मित नियम पुस्तिका के आधार पर बहु-स्तरीय सार्वजनिक प्रत्यय हटाकर पोर्ट और अवैध वर्णों का सत्यापन करता है, और [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) के लिए क्रॉस-सबडोमेन स्वचालित रूप से Cookie साझा करने की `CookieDomain` नीति प्रदान करता है।

## उपयोग उदाहरण

`moon.pkg` में आयात करें:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

अनुरोध का पंजीकरण-योग्य डोमेन स्वचालित रूप से निकालें और डिवाइस Cookie साझा करें:

```moonbit
// api.example.com.cn का Cookie Domain स्वचालित रूप से example.com.cn पर सेट करें
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// पंजीकरण-योग्य डोमेन को अलग से रिज़ॉल्व और सत्यापित करें
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## इंटरफ़ेस विवरण

- `auto_tld()`: अनुरोध डोमेन के आधार पर गतिशील रूप से पंजीकरण-योग्य डोमेन eTLD+1 की गणना करने वाली `@cookie.CookieDomain` नीति लौटाता है, एकल-लेबल डोमेन, IP या शुद्ध सार्वजनिक प्रत्यय मिलने पर Host-Only पर फ़ॉलबैक करता है
- `fixed(domain)`: इनपुट को वैध और गैर-सार्वजनिक प्रत्यय वाले पंजीकरण-योग्य डोमेन के रूप में सत्यापित करता है, पास होने पर निश्चित `@cookie.CookieDomain` बनाता है, अन्यथा `@cookie.CookieError::BadDomain` थ्रो करता है
- `registrable_domain(host)`: सामान्यीकृत होस्टनाम (पोर्ट, अंतिम बिंदु हटाकर और लोअरकेस में बदलकर) के अनुरूप eTLD+1 रिज़ॉल्व करता है, यदि इनपुट IP, localhost, शुद्ध सार्वजनिक प्रत्यय या व्याकरणिक रूप से अवैध है तो `None` लौटाता है
