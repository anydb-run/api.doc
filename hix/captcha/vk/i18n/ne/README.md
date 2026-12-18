# hix/captcha/vk

Redis / Valkey मा आधारित स्टेटलेस क्लिक क्याप्चा सीड स्टोरेज ब्याकएन्ड।

[captcha](https://github.com/anydb-run/api/tree/main/captcha) को `Store` ट्रेट कार्यान्वयन गर्दछ, जारी गरिएका च्यालेन्जहरूका हेक्साडेसिमल सीडहरूलाई TTL सहितको कुञ्जीका रूपमा Valkey वा Redis मा लेख्छ, र सत्यापनका क्रममा रिप्ले रोक्न एटोमिक डिलिट गर्छ; यो मल्टि-इन्स्टेन्स सेवा र Cloudflare Workers का स्टेटलेस डिप्लोइमेन्टका लागि उपयुक्त छ।

क्याप्चा मिडलवेयर र लाइन प्रोटोकल एन्क्यापसुलेसनका लागि [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) हेर्नुहोस्, Valkey क्लाइन्टका लागि [vk](https://github.com/anydb-run/api/tree/main/vk) हेर्नुहोस्।

## प्रयोग उदाहरण

`moon.pkg` मा समावेश गर्नुहोस्:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` कार्यान्वयन गर्ने कुनै पनि क्लाइन्ट इन्स्टेन्स पास गरेर स्टोरेज निर्माण गर्नुहोस् र क्याप्चा सेवामा जोड्नुहोस्:

```moonbit
// Valkey क्लाइन्ट वा Peer क्लाइन्ट प्रयोग गरेर स्टोरेज निर्माण गर्नुहोस् (डिफ़ाൾट कुञ्जी प्रिफिक्स "cap:" छ)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## इन्टरफेस विवरण

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` मा आधारित क्याप्चा स्टोरेज निर्माण गर्छ, डिफ़ाൾट कुञ्जी प्रिफिक्स `"cap:"` छ
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` कार्यान्वयन गरेर सत्यापनका लागि बाँकी सीड लेख्छ
- `Store::del(seed)`: `DEL <prefix><hex_seed>` कार्यान्वयन गरेर सीड उपभोग गर्छ र त्यो अवस्थित थियो कि होइन भनी फिर्ता गर्छ; तल्लो तहका ट्रान्समिसन वा प्रोटोकल एररहरूलाई एकीकृत रूपमा `StoreError` मा रूपान्तरण गर्छ
