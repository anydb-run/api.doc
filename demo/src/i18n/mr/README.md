# demo/app

क्रॉस-टार्गेट फुल-स्टॅक उदाहरण अ‍ॅप्लिकेशनचे मुख्य रूटिंग असेंब्ली पॅकेज, Native आणि Cloudflare Workers रनटाइमवर चालण्यास समर्थित.

कोड जनरेटरद्वारे तयार केलेल्या `/todo` आणि `/probe` RPC सेवा, हेल्थ-चेक एंडपॉइंट `/health`, क्लिक कॅप्चा, डिव्हाइस Cookie, रिक्वेस्ट-बॉडी लिमिटिंग, CORS, वास्तविक IP रिझॉल्यूशन आणि ट्रेस-लॉगिंग मिडलवेअर यांचा समावेश.

उदाहरण इंटरफेस व्याख्या [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) आणि [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) पाहा; जनरेट केलेला कोड [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) मध्ये.

## वापराचे उदाहरण

`moon.pkg` मध्ये आयात करा:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

रूटिंग सेवा बिल्ड करून ती होस्ट HTTP सर्व्हरशी जोडा:

```moonbit
// डिफॉल्ट इन-मेमरी कॅप्चा स्टोअर वापरून सेवा इन्स्टन्स बिल्ड करा
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// किंवा स्पष्टपणे स्वतःचा कॅप्चा स्टोअर पास करा (उदा. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

संपूर्ण-एंड इंटिग्रेशन चाचणी चालवून हेल्थ-चेक, कॅप्चा, बॅच RPC, स्ट्रीमिंग पुश आणि प्रोब इंटरफेस पडताळा:

```bash
moon test demo/app
```

## इंटरफेस स्पष्टीकरण

- `DEFAULT_BODY_LIMIT`: डिफॉल्ट रिक्वेस्ट-बॉडी बाइट मर्यादा, 1 MiB वर स्थिर
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: इन-मेमरी कॅप्चा स्टोअर वापरून संपूर्ण `@srv.Service` बिल्ड करते; वैध लांबीचे सॉल्ट दिले नसल्यास स्वयंचलित रँडम सॉल्ट तयार होते
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` अंमलबजावणी असलेला कोणताही स्टोअर बॅकएंड वापरून रूटिंग सेवा बिल्ड करते; क्रमाने हेल्थ-चेक, जनरेट केलेल्या RPC रूट आणि `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` जोडते
- `reset_demo_state()`: उदाहरणातील इन-मेमरी टू-डू स्टोअरची स्थिती रीसेट करते (चाचणी विलगीकरणासाठी)
