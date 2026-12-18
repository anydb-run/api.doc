# demo/app

क्रस-टार्गेट फुल-स्ट्याक उदाहरण एप्लिकेसनको मुख्य राउटिङ असेम्बली प्याकेज, जसले Native र Cloudflare Workers दुवैमा सञ्चालन समर्थन गर्छ।

कोड जेनेरेटरद्वारा उत्पन्न `/todo` र `/probe` RPC सेवाहरू, हेल्थ चेक एन्डपोइन्ट `/health`, क्लिक क्याप्चा, डिभाइस Cookie, रिक्वेस्ट बडी साइज सीमा, CORS, वास्तविक IP रिजोल्युसन र ट्रेस लग मिडलवेयरहरूलाई एकीकृत गर्छ।

उदाहरण इण्टरफेस परिभाषाहरू [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) र [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) मा हेर्नुहोस्, जेनेरेट गरिएको कोड [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) मा हेर्नुहोस्।

## प्रयोगको उदाहरण

यसलाई `moon.pkg` मा आयात गर्नुहोस्：

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

राउटर सेवा निर्माण गरी होस्ट HTTP सर्भरमा माउन्ट गर्नुहोस्：

```moonbit
// डिफल्ट इन-मेमोरी क्याप्चा स्टोर प्रयोग गरेर सेवा इन्स्टान्स निर्माण गर्नुहोस्
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// वा कस्टम क्याप्चा स्टोर स्पष्ट रूपमा पास गर्नुहोस्（उदाहरणका लागि @captcha_vk.VkCaptchaStore）
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

हेल्थ चेक, क्याप्चा, ब्याच RPC, स्ट्रिमिङ पुश र प्रोब इण्टरफेसहरू प्रमाणित गर्न फुल-स्ट्याक इन्टिग्रेसन परीक्षणहरू चलाउनुहोस्：

```bash
moon test demo/app
```

## इण्टरफेस विवरण

- `DEFAULT_BODY_LIMIT`：डिफल्ट रिक्वेस्ट बडीको अधिकतम बाइट साइज, जुन 1 MiB मा निश्चित छ
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：मेमोरी क्याप्चा स्टोर प्रयोग गरेर पूर्ण `@srv.Service` निर्माण गर्छ, वैध लम्बाइको साल्ट उपलब्ध नगराइएको अवस्थामा स्वतः र्यान्डम रूपमा सिर्जना गर्छ
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：`@captcha.Store` कार्यान्वयन गर्ने कुनै पनि स्टोरेज ब्याकएन्ड प्रयोग गरेर राउटर सेवा निर्माण गर्छ, र क्रमशः हेल्थ चेक, जेनेरेट गरिएका RPC राउटहरू तथा `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` माउन्ट गर्छ
- `reset_demo_state()`：उदाहरणको इन-मेमोरी टु-डू स्टोरेज अवस्था रिसेट गर्छ（परीक्षण अलगावका लागि）
