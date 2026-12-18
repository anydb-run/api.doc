# hix/cookie

अवस्था-रहित उपकरण कुकी (डिफल्ट नाम `i`) जारी गर्ने, स्वतः नवीकरण गर्ने र असमकालिक प्रयोगकर्ता पहिचान निकाल्ने मिडलवेयर।

प्रत्येक उपकरण पहिचान 16 बाइटको क्रिप्टोग्राफिक यादृच्छिक मान र 3 बाइटको जारी गरिएको दिन सङ्ख्याबाट बनेको 26 अक्षरको base64url स्ट्रिङ हो। पहिलो पटक पहुँच गर्दा स्वतः `HttpOnly` दीर्घकालीन कुकी जारी गरिन्छ, नवीकरण अन्तराल पुगेपछि स्वतः नवीकरण गरिन्छ र आवश्यकताअनुसार प्रयोगकर्ता सत्र आईडी लेजी लोड गर्ने सुविधा पनि उपलब्ध छ।

सार्वजनिक प्रत्यय सूचीका आधारमा पंजीकरणयोग्य डोमेन eTLD+1 स्वतः निकालेर उप-डोमेनहरूबीच कुकी साझा गर्नुपरेमा, [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) सँग प्रयोग गर्नुहोस्।

## प्रयोगको उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

मिडलवेयर कन्फिगर गर्नुहोस् र RPC प्रशोधन फलनमा उपकरण तथा प्रयोगकर्ता पहिचान निकाल्नुहोस्:

```moonbit
// प्रयोगकर्ता पहिचान खोज्ने कलब्याकसहितको मिडलवेयर निर्माण गर्नुहोस्
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL ले भ्रमणकर्ता जनाउँछ, शून्यबाहेकको मानले लगइन भइसकेको प्रयोगकर्ता आईडी जनाउँछ
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC प्रशोधन फलनमा आवश्यकताअनुसार निकाल्नुहोस् (एकै ब्याचभित्र परिणाम स्वतः क्यास हुन्छ)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## अन्तरफलक विवरण

### मिडलवेयर र डोमेन नीति

- `CookieI()`: डिफल्ट उपकरण कुकी मिडलवेयर निर्माण गर्छ (नाम `"i"`, केवल वर्तमान डोमेन, डिफल्ट 12 दिनको नवीकरण)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: असमकालिक प्रयोगकर्ता पहिचान विश्लेषण कलब्याक निर्माण गरी माउन्ट गर्छ; पछिल्लो फलनले थप `@srv.Request` पनि स्वीकार गर्छ
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: कुकी नाम, डोमेन नीति, `Secure` गुण र `X-Forwarded-Host` लाई विश्वसनीय मान्ने/नमान्ने कन्फिगर गर्छ
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: नवीकरण अन्तराल र क्लक स्रोत सेट गर्छ
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: मौज्दाद उदाहरणका लागि असमकालिक प्रयोगकर्ता पहिचान विश्लेषक सेट वा प्रतिस्थापन गर्छ
- `CookieI::wrap(next)`: `@srv.Layer` कार्यान्वयन गर्छ, उपकरण पहिचान र खोज कलब्याकलाई अनुरोध गुणहरूमा समावेश गर्छ तथा आवश्यकताअनुसार `Set-Cookie` लेख्छ
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, निश्चित डोमेन वा अनुकूलित विश्लेषणको `Domain` नीति परिभाषित गर्छ

### पहिचान निष्कर्षण र डेटा प्रकारहरू

- `extract_device(ctx)`: वर्तमान ब्याचको `DeviceId` निकाल्छ; मिडलवेयर माउन्ट नभएको अवस्थामा अस्थायी रूपमा नयाँ पहिचान उत्पन्न गर्छ
- `extract_guest_uid(ctx)`: कन्फिगर गरिएको खोज कलब्याक कल गरेर `GuestUid` निकाल्छ (लगइन नभएको अवस्थामा `0`), र यसको ब्याचभित्रको क्यास `extract_uid` सँग साझा हुन्छ
- `extract_uid(ctx)`: लगइन भइसकेको प्रयोगकर्ताको `Uid` निकाल्छ; खोजले `0` फर्काएमा `NeedSignin` स्टेटस त्रुटि उत्पन्न गर्छ
- `DeviceId`: `to_bytes()`, `to_base64()` (22 अक्षरको रुट कुञ्जी), `is_new()` र `is_renewed()` उपलब्ध गराउँछ
- `Uid` / `GuestUid`: प्रयोगकर्ता पहिचानका प्याकेजिङ प्रकारहरू हुन्, जसबाट `val()` मार्फत `UInt64` पहिचान प्राप्त गर्न सकिन्छ
- `CookieError`: कन्फिगरेसन सत्यापन त्रुटि हो, जसमा `BadDomain`, `BadName` र `message()` समावेश छन्

### एन्कोडिङ र स्थिराङ्क सहायता

- `b64url_encode(data)` / `b64url_decode(str)`: प्याडिङरहित base64url एन्कोडिङ र डिकोडिङ
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: डोमेन मानकीकरण र वाक्यात्मकता सत्यापनका सहायक फलनहरू
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: कुकीको डिफल्ट नाम, डिफल्ट नवीकरण सेकेन्ड, उपकरण पहिचानका बाइट सङ्ख्या र वैधता अवधिको अधिकतम सीमा जनाउने स्थिराङ्कहरू
