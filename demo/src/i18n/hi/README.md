# demo/app

क्रॉस-टारगेट फुल-स्टैक उदाहरण एप्लिकेशन का कोर रूटिंग असेंबली पैकेज, जो Native और Cloudflare Workers दोनों पर चलने का समर्थन करता है।

कोड जनरेटर द्वारा उत्पन्न `/todo` और `/probe` RPC सेवाओं, हेल्थ चेक एंडपॉइंट `/health`, क्लिक कैप्चा, डिवाइस कुकी, रिक्वेस्ट बॉडी रेट लिमिटिंग, CORS, वास्तविक IP पार्सिंग और ट्रेस लॉगिंग मिडलवेयर को एकीकृत करता है।

उदाहरण इंटरफ़ेस परिभाषा के लिए [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) और [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) देखें; जनरेट किए गए कोड के लिए [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) देखें।

## उपयोग का उदाहरण

`moon.pkg` में इसे शामिल करें:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

रूटिंग सेवा बनाएँ और इसे होस्ट HTTP सर्वर से माउंट करें:

```moonbit
// डिफ़ॉल्ट इन-मेमोरी कैप्चा स्टोरेज का उपयोग करके सेवा इंस्टेंस बनाएँ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// या स्पष्ट रूप से कस्टम कैप्चा स्टोरेज पास करें (जैसे @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

सभी प्लेटफ़ॉर्म पर इंटीग्रेशन टेस्ट चलाएँ जो हेल्थ चेक, कैप्चा, बैच RPC, स्ट्रीमिंग पुश और प्रोब इंटरफ़ेस का सत्यापन करते हैं:

```bash
moon test demo/app
```

## इंटरफ़ेस विवरण

- `DEFAULT_BODY_LIMIT`: डिफ़ॉल्ट रिक्वेस्ट बॉडी की बाइट सीमा, जो स्थिर रूप से 1 MiB है
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: इन-मेमोरी कैप्चा स्टोरेज का उपयोग करके पूर्ण `@srv.Service` बनाता है; यदि वैध लंबाई का सॉल्ट मान प्रदान नहीं किया जाता है, तो स्वतः एक यादृच्छिक सॉल्ट जनरेट किया जाता है
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: किसी भी `@captcha.Store` कार्यान्वयन वाले स्टोरेज बैकएंड का उपयोग करके रूटिंग सेवा बनाता है, और क्रमशः हेल्थ चेक, जनरेटेड RPC रूट तथा `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` को माउंट करता है
- `reset_demo_state()`: उदाहरण की इन-मेमोरी टू-डू स्टोरेज स्थिति को रीसेट करता है (टेस्ट आइसोलेशन के लिए)
