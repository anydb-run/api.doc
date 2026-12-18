# hix/cookie/psl

सार्वजनिक पश्चात्यांच्या सूचीवर आधारित नोंदणीय डोमेन विश्लेषण आणि Cookie डोमेन धोरणाचा विस्तार।

आंतर्निहित नियम संग्रहाद्वारे अनेक-स्तरीय सार्वजनिक पश्चात्य काढून टाकून पोर्ट आणि अवैध वर्णांची पडताळणी केली जाते, [hix/cookie](https://github.com/anydb-run/api/tree/main/hix/cookie) साठी उप-डोमेन संप्रेषनात स्वयंचलित Cookie सामायिकरणाचे `CookieDomain` धोरण प्रदान होते।

## वापराचा नमुना

`moon.pkg` मध्ये समाविष्ट कराः

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/cookie/psl",
  "anydb/api/http/srv",
}
```

अनुरोधाचे नोंदणीयोग्य डोमेन स्वयंचलितपणे काढून उपकरण Cookie सामायिक कराः

```moonbit
// api.example.com.cn चे Cookie Domain स्वयंचलितपणे example.com.cn म्हणून सेट करते
let layer = @cookie.CookieI()
  .with_domain(@psl.auto_tld())
  .with_trusted_forwarded_host(true)

let svc = @srv.Router()
  .get("/ping", (_req, sink) => @srv.send_text(sink, 200, "pong"))
  .layer(layer)

// स्वतंत्रपणे नोंदणीयोग्य डोमेन विश्लेषित व पडताळणी करते
let root = @psl.registrable_domain("API.Example.CO.UK.:443") // Some("example.co.uk")
let fixed_dom = try! @psl.fixed("Shop.Example.NET")
ignore((svc, root, fixed_dom))
```

## इंटरफेस स्पष्टीकरण

- `auto_tld()`: अनुरोध डोमेननुसार डायनामिक नोंदणीयोग्य डोमेन eTLD+1 गणना करणाऱ्या `@cookie.CookieDomain` धोरण परत करते; एकल लेबल डोमेन, IP किंवा शुद्ध सार्वजनिक पश्चात्य आढळल्यास Host-Only वर परत येते
- `fixed(domain)`: इनपुट वैध आणि सार्वजनिक पश्चात्य नसलेले नोंदणीयोग्य डोमेन आहे का ते पडताळते; यशस्वी झाल्यावर स्थिर `@cookie.CookieDomain` तयार करते, अन्यथा `@cookie.CookieError::BadDomain` टाकते
- `registrable_domain(host)`: सामान्यीकृत होस्टनेम (पोर्ट काढून, शेवटीचे बिंदू काढून आणि लघु वर्णात रूपांतरित) मधील eTLD+1 विश्लेषित करते; इनपुट IP, localhost, शुद्ध सार्वजनिक पश्चात्य किंवा व्याकरणदृष्ट्या अवैध असल्यास `None` परत करते
