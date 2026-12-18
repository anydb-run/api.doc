# hix/captcha/vk

Redis / Valkey पर आधारित स्टेटलेस क्लिक कैप्चा सीड स्टोरेज बैकएंड।

[captcha](https://github.com/anydb-run/api/tree/main/captcha) का `Store` फ़ीचर लागू करता है, जो जारी किए गए चैलेंज के हेक्साडेसिमल सीड को TTL-युक्त की के रूप में Valkey या Redis में लिखता है, और सत्यापन के समय रिप्ले से बचाने हेतु एटॉमिक डिलीशन करता है। यह मल्टी-इंस्टेंस सेवाओं और Cloudflare Workers के स्टेटलेस डिप्लॉयमेंट के लिए उपयुक्त है।

कैप्चा मिडलवेयर और लाइन प्रोटोकॉल एनकैप्सुलेशन के लिए [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) देखें, Valkey क्लाइंट के लिए [vk](https://github.com/anydb-run/api/tree/main/vk) देखें।

## उपयोग का उदाहरण

`moon.pkg` में इम्पोर्ट करें:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` को लागू करने वाले किसी भी क्लाइंट इंस्टेंस को पास करके स्टोरेज बनाएँ और इसे कैप्चा सेवा से जोड़ें:

```moonbit
// Valkey क्लाइंट या Peer क्लाइंट का उपयोग करके स्टोरेज बनाएँ (डिफ़ॉल्ट की प्रीफ़िक्स "cap:" है)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## इंटरफ़ेस विवरण

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` पर आधारित कैप्चा स्टोरेज बनाता है, डिफ़ॉल्ट की प्रीफ़िक्स `"cap:"` है
- `Store::put(seed, ttl_s~)`: `SET <prefix><hex_seed> 1 EX <ttl_s>` निष्पादित करके सत्यापन हेतु प्रतीक्षित सीड को लिखता है
- `Store::del(seed)`: `DEL <prefix><hex_seed>` निष्पादित करके सीड को उपभोग करता है और लौटाता है कि वह मौजूद था या नहीं; अंतर्निहित ट्रांसमिशन या प्रोटोकॉल त्रुटियों को समान रूप से `StoreError` में परिवर्तित किया जाता है
