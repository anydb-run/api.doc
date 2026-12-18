# hix/cookie/psl

सार्वजनिक प्रत्यय सूचीमा आधारित पंजीकरणयोग्य डोमेन विश्लेषण र कुकी डोमेन नीति विस्तार।

अंतर्निहित नियम पुस्तिकाका आधारमा बहुस्तरीय सार्वजनिक प्रत्ययहरू हटाएर पोर्ट र अवैध अक्षरहरूको जाँच गर्छ, र [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) का लागि उपडोमेनहरूबीच कुकी स्वतः साझा गर्ने `CookieDomain` नीति प्रदान गर्छ।

## प्रयोगको उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

अनुरोधको पंजीकरणयोग्य डोमेन स्वतः निकालेर डिभाइसको कुकी साझा गर्नुहोस्:

```moonbit
// api.example.com.cn को Cookie Domain लाई स्वतः example.com.cn मा सेट गर्छ
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// पंजीकरणयोग्य डोमेनलाई छुट्टै विश्लेषण र जाँच गर्छ
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## इन्टरफेस विवरण

- `auto_tld()`：अनुरोधको डोमेनअनुसार गतिशील रूपमा गणना गरिएको पंजीकरणयोग्य डोमेन eTLD+1 को `@cookie.CookieDomain` नीति फिर्ता गर्छ; एकल-ट्याग डोमेन, IP वा विशुद्ध सार्वजनिक प्रत्यय भेटिए Host-Only मा फर्किन्छ
- `fixed(domain)`：इनपुट वैध र सार्वजनिक प्रत्यय नभएको पंजीकरणयोग्य डोमेन हो कि होइन भनी जाँच गर्छ; जाँच पार गरेपछि निश्चित `@cookie.CookieDomain` निर्माण गर्छ, अन्यथा `@cookie.CookieError::BadDomain` उत्पन्न गर्छ
- `registrable_domain(host)`：मानकीकृत होस्टनाम (पोर्ट र अन्त्यको बिन्दु हटाएर तथा साना अक्षरमा रूपान्तरण गरेर) सँग सम्बन्धित eTLD+1 विश्लेषण गर्छ; इनपुट IP, localhost, विशुद्ध सार्वजनिक प्रत्यय वा सिNTAX अवैध भए `None` फिर्ता गर्छ
