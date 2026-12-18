# hix/cookie

अवस्था-रहित उपकरण कुकी (डीफॉल्ट नाव `i`) जारी करणे, स्वयंचलित नूतनीकरण व असमकालिक वापरकर्ता ओळख काढण्याचे मिडलवेअर।

प्रत्येक उपकरण ओळख 16 बाइट क्रिप्टोग्राफिक यादृच्छिक मूल्य व 3 बाइट जारी दिवस यांचे 26 वर्णांच्या base64url स्ट्रिंगमध्ये कोड केले जाते. पहिल्या प्रवेशावर स्वयंचलितपणे `HttpOnly` दीर्घकालीन कुकी पाठवली जाते; नूतनीकरण अंतराल पूर्ण झाल्यावर ती स्वयंचलितपणे रोलओव्हर होते. तसेच गरजेनुसार वापरकर्ता सत्र ID लेझी-लोड करण्याची सुविधाही आहे।

सार्वजनिक प्रत्यय सूचीच्या आधारे नोंदणीयोग्य डोमेन eTLD+1 स्वयंचलितपणे काढून उपडोमेनमध्ये कुकी सामायिक करायची असल्यास, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) वापरा।

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

मिडलवेअर कॉन्फिगर करा आणि RPC हँडलर फंक्शनमध्ये उपकरण व वापरकर्ता ओळख काढा:

```moonbit
// वापरकर्ता ओळख शोधण्याच्या कॉलबॅकसह मिडलवेअर तयार करा
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL परतवले तर तो पाहुणा; शून्येतर मूल्य म्हणजे लॉगिन केलेल्या वापरकर्त्याचा ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC हँडलर फंक्शनमध्ये गरजेनुसार काढा (एकाच बॅचमध्ये निकाल स्वयंचलितपणे कॅश होतात)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## इंटरफेस विवरण

### मिडलवेअर आणि डोमेन धोरण

- `CookieI()`: डीफॉल्ट उपकरण कुकी मिडलवेअर तयार करते (नाव `"i"`, केवळ सध्याचा डोमेन, डीफॉल्ट 12 दिवसांचे नूतनीकरण)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: असमकालिक वापरकर्ता ओळख विश्लेषण कॉलबॅक तयार करून जोडते; दुसऱ्याला अतिरिक्त `@srv.Request` मिळतो
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: कुकीचे नाव, डोमेन धोरण, `Secure` गुणधर्म व `X-Forwarded-Host` विश्वासार्ह आहे की नाही हे कॉन्फिगर करते
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: नूतनीकरण अंतराल व क्लॉक स्रोत सेट करते
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: विद्यमान इन्स्टन्ससाठी असमकालिक वापरकर्ता ओळख विश्लेषक सेट किंवा बदलते
- `CookieI::wrap(next)`: `@srv.Layer` अंमलबजावणी करते; उपकरण ओळख व शोध कॉलबॅक विनंती गुणधर्मांमध्ये समाविष्ट करून गरजेनुसार `Set-Cookie` लिहिते
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, निश्चित डोमेन किंवा स्वयंसिद्ध विश्लेषणाचे `Domain` धोरण परिभाषित करते

### ओळख काढणे आणि डेटा प्रकार

- `extract_device(ctx)`: सध्याच्या बॅचमधील `DeviceId` काढते; मिडलवेअर जोडलेले नसल्यास तात्पुरते नवीन ओळख तयार करते
- `extract_guest_uid(ctx)`: कॉन्फिगर केलेला शोध कॉलबॅक कॉल करून `GuestUid` काढते (लॉगिन नसल्यास `0`); `extract_uid` शी बॅच-अंतर्गत कॅश सामायिक करते
- `extract_uid(ctx)`: लॉगिन केलेल्या वापरकर्त्याची `Uid` काढते; शोध `0` परतवल्यास `NeedSignin` स्थिती-त्रुटी टाकते
- `DeviceId`: `to_bytes()`, `to_base64()` (22 वर्णांची रूट की), `is_new()` व `is_renewed()` प्रदान करते
- `Uid` / `GuestUid`: वापरकर्ता ओळखचे पॅकेजिंग प्रकार; `val()` मधून `UInt64` ओळख मिळते
- `CookieError`: कॉन्फिगरेशन सत्यापन त्रुटी; `BadDomain`, `BadName` व `message()` समाविष्ट आहेत

### एन्कोडिंग व स्थिरांक साहाय्यक

- `b64url_encode(data)` / `b64url_decode(str)`: पॅडिंगविना base64url एन्कोड/डिकोड
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: डोमेन नॉर्मलायझेशन व सिंटॅक्स सत्यापनाचे साहाय्यक फंक्शन्स
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: कुकी डीफॉल्ट नाव, डीफॉल्ट नूतनीकरण सेकंद, उपकरण ओळखीचे बाइट व वैधता-मर्यादा स्थिरांक
