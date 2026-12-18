# hix/cookie

अवस्थारहित डिवाइस कॉकी (निर्धारित नाम `i`) जारीकरण, स्वतः-नवीनीकरण व असिंक्रन उपयोगकर्ता पहचान निष्कर्षण मध्यवर्ती।

प्रत्येक डिवाइस पहचान 16 बाइट क्रिप्टोग्राफ़िक रैंडम नंबर व 3 बाइट जारीकरण दिनों को 26 अक्षरों की base64url स्ट्रिंग में एन्कोड की जाती है; प्रथम पहुँच पर स्वतः `HttpOnly` दीर्घकालिक कॉकी जारी की जाती है, नवीनीकरण अंतराल पूर्ण होने पर स्वतः रोलिंग नवीनीकरण होता है, साथ ही आवश्यकतानुसार उपयोगकर्ता सत्र ID का लेज़ी लोडिंग भी समर्थित है।

यदि सार्वजनिक पछेवाह सूची (Public Suffix List) के आधार पर पंजीकरणयोग्य डोमेन eTLD+1 का स्वतः निष्कर्षण कर उप-डोमेन पार कॉकी साझा करना हो, तो [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) के साथ प्रयोग करें।

## उपयोग उदाहरण

`moon.pkg` में उद्धृत करें:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

मध्यवर्ती कॉन्फ़िगर करें व RPC हैंडलर फ़ंक्शन में डिवाइस तथा उपयोगकर्ता पहचान निष्कर्षित करें:

```moonbit
// उपयोगकर्ता पहचान क्वेरी कॉलबैक के साथ मध्यवर्ती निर्माण करें
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL वापस करने का अर्थ अतिथि है, गैर-शून्य का अर्थ लॉगिन उपयोगकर्ता ID है
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC हैंडलर फ़ंक्शन में आवश्यकतानुसार निष्कर्षित करें (समान बैच के भीतर परिणाम स्वतः कैश किए जाते हैं)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## इंटरफ़ेस विवरण

### मध्यवर्ती व डोमेन नीति

- `CookieI()`: मूल डिवाइस कॉकी मध्यवर्ती निर्माण (नाम `"i"`, केवल वर्तमान डोमेन, मूल 12 दिन नवीनीकरण)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: असिंक्रन उपयोगकर्ता पहचान पार्सिंग कॉलबैक निर्माण व अटैच; पश्चात् वाला अतिरिक्त रूप से `@srv.Request` स्वीकार करता है
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: कॉकी नाम, डोमेन नीति, `Secure` गुण व `X-Forwarded-Host` पर विश्वास का कॉन्फ़िगरेशन
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: नवीनीकरण अंतराल व घड़ी स्रोत सेट करें
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: विद्यमान इंस्टेंस के लिए असिंक्रन उपयोगकर्ता पहचान रिसॉल्वर सेट या प्रतिस्थापित करें
- `CookieI::wrap(next)`: `@srv.Layer` क्रियान्वित करता है, डिवाइस पहचान व क्वेरी कॉलबैक को अनुरोध गुणों में इंजेक्ट करता है व आवश्यकतानुसार `Set-Cookie` लिखता है
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, निश्चित डोमेन या कस्टम पार्सिंग की `Domain` नीति परिभाषित करें

### पहचान निष्कर्षण व डेटा प्रकार

- `extract_device(ctx)`: वर्तमान बैच की `DeviceId` निष्कर्षित करता है; यदि मध्यवर्ती अटैच न हो तो नई पहचान अस्थायी रूप से जनरेट करता है
- `extract_guest_uid(ctx)`: कॉन्फ़िगर किए गए क्वेरी कॉलबैक को कॉल कर `GuestUid` निष्कर्षित करता है (न लॉगिन होने पर `0`), व `extract_uid` के साथ बैच-आंतरिक कैश साझा करता है
- `extract_uid(ctx)`: लॉगिन उपयोगकर्ता की `Uid` निष्कर्षित करता है; यदि क्वेरी `0` वापस करे तो `NeedSignin` स्थिति त्रुटि उत्पन्न होती है
- `DeviceId`: `to_bytes()`, `to_base64()` (22 अक्षर रूटिंग की), `is_new()` व `is_renewed()` प्रदान करता है
- `Uid` / `GuestUid`: उपयोगकर्ता पहचान रैपर प्रकार, `val()` से `UInt64` पहचान प्राप्त करें
- `CookieError`: कॉन्फ़िगरेशन मान्यता त्रुटि, जिसमें `BadDomain`, `BadName` व `message()` सम्मिलित हैं

### एन्कोडिंग व स्थिरांक सहायक

- `b64url_encode(data)` / `b64url_decode(str)`: पैडिंग-रहित base64url एन्कोडिंग/डिकोडिंग
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: डोमेन सामान्यीकरण व सिंटैक्स मान्यता सहायक फ़ंक्शन
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: कॉकी निर्धारित नाम, निर्धारित नवीनीकरण सेकंड, डिवाइस पहचान बाइट संख्या व वैधता-सीमा स्थिरांक
