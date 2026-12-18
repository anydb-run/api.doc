# hix/captcha/vk

Redis / Valkey वर आधारित स्टेटलेस क्लिक कॅप्चा सीड स्टोरेज बॅकएंड.

[captcha](https://github.com/anydb-run/api/tree/main/captcha) चे `Store` फीचर अंमलबजावणी करते. जारी केलेल्या चॅलेंजचे हेक्सडेसिमल सीड TTL असलेल्या कीसह Valkey किंवा Redis मध्ये लिहिते आणि पडताळणीदरम्यान रिप्ले रोखण्यासाठी अणुस्तरावर डिलीशन करते. हे अनेक इन्स्टन्स असलेल्या सेवा आणि Cloudflare Workers मधील स्टेटलेस डिप्लॉयमेंटसाठी उपयुक्त आहे.

कॅप्चा मिडलवेअर आणि लाइन प्रोटोकॉल फासिंगसाठी [hix/captcha](https://github.com/anydb-run/api/tree/main/hix/captcha) पहा. Valkey क्लायंटसाठी [vk](https://github.com/anydb-run/api/tree/main/vk) पहा.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/captcha/vk" @captcha_vk,
}
```

`@vk_client.Executor` अंमलबजावणी करणारे कोणतेही क्लायंट इन्स्टन्स पास करून स्टोरेज तयार करा आणि कॅप्चा सेवेशी जोडा:

```moonbit
// Valkey क्लायंट किंवा Peer क्लायंट वापरून स्टोरेज तयार करा (डीफॉल्ट की प्रीफिक्स "cap:" आहे)
let store = @captcha_vk.VkCaptchaStore(vk_exec, prefix="cap:")
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(store, salt)
let layer = @captcha.CaptchaLayer(cap)
ignore(layer)
```

## इंटरफेसचा оळख

- `VkCaptchaStore(exec, prefix?)`: `@vk_client.Executor` वर आधारित कॅप्चा स्टोरेज तयार करते. डीफॉल्ट की प्रीफिक्स `"cap:"` आहे.
- `Store::put(seed, ttl_s~)`: पडताळणीसाठीच्या सीड लिहिण्यासाठी `SET <prefix><hex_seed> 1 EX <ttl_s>` चालवते.
- `Store::del(seed)`: `DEL <prefix><hex_seed>` चालवून सीड उपयुक्त करून टाकते आणि ते अस्तित्वात होते की नाही ते परत देते. तळांतर्गत ट्रान्समिशन किंवा प्रोटोकॉलमधील त्रुटी एकसमान `StoreError` मध्ये रूपांतरित केल्या जातात.
