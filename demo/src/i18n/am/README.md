# demo/app

የተለያዩ ዒላማዎችን የሚገልጹ ሙሉ-ስታክ ምሳሌ መተግበሪያ ዋና የመንገድ ማስተሳሰሪያ ፓኬጅ ሲሆን፣ Native እና Cloudflare Workers አሠጣጥ ላይ እንዲሰራ ይደግፋል።

በኮድ ጀነሬተር የተፈጠሩትን `/todo` እና `/probe` RPC አገልግሎቶች፣ የጤና ምርመራ ኤንድፖይንት `/health`፣ የክሊክ ካፕቻ፣ የመሣሪያ Cookie፣ የጥያቄ አካል ገደብ፣ CORS፣ የእውነተኛ IP ትንተና እና የሰንሰለት ሎግ ሚድልዌር ያካትታል።

የምሳሌ መተግበሪያ መግለጫዎችን በ[demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) እና [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ይመልከቱ፤ የተፈጠረውን ኮድ ደግሞ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) ላይ ያገኙ።

## የአጠቃቀም ምሳሌ

በ`moon.pkg` ውስጥ ያስገቡ፦

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

የመንገድ አገልግሎቱን ገንብተው በአስተናጋጅ HTTP ሰርቨር ላይ አስተካክሉ፦

```moonbit
// በነባሪ የሜሞሪ ካፕቻ ማከማቻ የአገልግሎት ኢንስታንስን ገንቡ
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// ወይም የተለየ የካፕቻ ማከማቻን (ለምሳሌ @captcha_vk.VkCaptchaStore) በግልጽ አስገቡ
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

የጤና ምርመራን፣ ካፕቻን፣ የቡድን RPCን፣ የስትሪም ማስተላለፍን እና የመመርመሪያ ኢንተርፌሱን ለማረጋገጥ የሙሉ-ኤንድ የውህደት ሙከራውን አስፈጽሙ፦

```bash
moon test demo/app
```

## የኢንተርፌስ መግለጫ

- `DEFAULT_BODY_LIMIT`፦ የጥያቄ አካል የነባሪ የባይቶች ከፍተኛ ወሰን ሲሆን፣ በቋሚነት 1 MiB ነው።
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`፦ የሜሞሪ ካፕቻ ማከማቻን በመጠቀም ሙሉ `@srv.Service`ን ይገነባል፤ ተስማሚ ርዝመት ያለው የሶልት እሴት ካልተሰጠ በራሱ በዘፈቀደ ይፈጥራል።
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`፦ `@captcha.Store`ን የሚተገበር ማንኛውንም የማከማቻ ባክኤንድ በመጠቀም የመንገድ አገልግሎትን ይገነባል፤ በተከታታይ የጤና ምርመራን፣ የተፈጠሩትን RPC መንገዶች እንዲሁም `CaptchaLayer`፣ `CookieI`፣ `BodyLimit`፣ `Cors`፣ `RealIp` እና `TraceLog`ን ያስተካክላል።
- `reset_demo_state()`፦ በምሳሌው የሜሞሪ ውስጥ ያለውን የመዘከሪያዎች ማከማቻ ሁኔታ ይመለስታል (ለሙከራ ለይቶ ለማቆየት)።
