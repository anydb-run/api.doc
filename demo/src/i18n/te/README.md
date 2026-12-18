# demo/app

బహు-లక్ష్యాల ఫుల్-స్టాక్ ఉదాహరణ అప్లికేషన్ యొక్క ముఖ్యమైన రూటింగ్ అసెంబ్లీ ప్యాకేజీ; Native మరియు Cloudflare Workers రన్‌టైమ్‌లను సపోర్ట్ చేస్తుంది.

కోడ్ జనరేటర్ ద్వారా ఉత్పత్తి అయిన `/todo` మరియు `/probe` RPC సర్వీసులు, హెల్త్ చెక్ ఎండ్‌పాయింట్ `/health`, క్లిక్ క్యాప్చా, డివైస్ కుకీలు, రిక్వెస్ట్ బాడీ రేట్‌లిమిటింగ్, CORS, వాస్తవ IP రిసోల్యూషన్ మరియు ట్రేస్ లాగ్ మిడిల్‌వేర్‌లను సమగ్రం చేస్తుంది.

ఉదాహరణ ఇంటర్‌ఫేస్ నిర్వచనాల కోసం [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) మరియు [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) చూడండి; జనరేట్ చేసిన కోడ్ కోసం [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) చూడండి.

## ఉపయోగ ఉదాహరణ

`moon.pkg`లో ఇంపార్ట్ చేయండి:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

రూటింగ్ సర్వీస్‌ను నిర్మించి హోస్ట్ HTTP సర్వర్‌కు మౌంట్ చేయండి:

```moonbit
// డిఫాల్ట్ ఇన్-మెమరీ క్యాప్చా స్టోరేజ్‌తో సర్వీస్ ఇన్‌స్టాన్స్‌ను నిర్మించండి
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// లేదా కస్టమ్ క్యాప్చా స్టోరేజ్‌ను స్పష్టంగా అందించండి (ఉదా: @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

హెల్త్ చెక్, క్యాప్చా, బ్యాచ్ RPC, స్ట్రీమింగ్ పుష్ మరియు ప్రోబ్ ఇంటర్‌ఫేస్‌లను ధృవీకరించడానికి ఫుల్-ఎండ్ ఇంటిగ్రేషన్ టెస్టులను నడపండి:

```bash
moon test demo/app
```

## ఇంటర్‌ఫేస్ వివరణలు

- `DEFAULT_BODY_LIMIT`: డిఫాల్ట్ రిక్వెస్ట్ బాడీ బైట్ పరిమితి, స్థిరంగా 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ఇన్-మెమరీ క్యాప్చా స్టోరేజ్‌తో పూర్తి `@srv.Service`ను నిర్మిస్తుంది; ధర్మబద్ధమైన పొడవైన సాల్ట్ విలువ అందించకపోతే స్వయంచాలకంగా యాదృచ్ఛికంగా సృష్టిస్తుంది
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ఏదైనా `@captcha.Store` అమలు చేసే స్టోరేజ్ బ్యాకెండ్‌తో రూటింగ్ సర్వీస్‌ను నిర్మిస్తుంది; క్రమంగా హెల్త్ చెక్, జనరేట్ చేసిన RPC రూట్లు మరియు `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`లను మౌంట్ చేస్తుంది
- `reset_demo_state()`: ఉదాహరణ ఇన్-మెమరీ టు-డూ స్టోరేజ్ స్థితిని రీసెట్ చేస్తుంది (టెస్ట్ ఐసోలేషన్ కోసం)
