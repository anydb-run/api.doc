# demo/app

ક્રોસ-ટાર્ગેટ ફુલ-સ્ટેક ઉદાહરણ એપ્લિકેશનનું મુખ્ય રૂટિંગ એસેમ્બલી પેકેજ, જે Native અને Cloudflare Workers પર ચલણને સપોર્ટ કરે છે.

કોડ જનરેટર દ્વારા ઉત્પન્ન `/todo` અને `/probe` RPC સેવાઓ, હેલ્થ ચેક એન્ડપોઇન્ટ `/health`, ક્લિક કેપ્ચા, ડિવાઇસ કૂકી, રિક્વેસ્ટ બોડી લિમિટિંગ, CORS, વાસ્તવિક IP રિઝોલ્યુશન અને લિંક લૉગિંગ મિડલવેરનું એકીકરણ.

ઉદાહરણ ઇન્ટરફેસ વ્યાખ્યાઓ માટે [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) અને [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) જુઓ; જનરેટ કરેલો કોડ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) માં જુઓ.

## ઉપયોગનું ઉદાહરણ

`moon.pkg` માં આમદાન કરો:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

રૂટિંગ સેવા બનાવો અને હોસ્ટ HTTP સર્વર સાથે માઉન્ટ કરો:

```moonbit
// ડિફૉલ્ટ મેમરી કેપ્ચા સ્ટોરનો ઉપયોગ કરીને સેવા ઇન્સ્ટન્સ બનાવો
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// અથવા કસ્ટમ કેપ્ચા સ્ટોર સ્પષ્ટપણે પાસ કરો (દાખલા તરીકે @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

હેલ્થ ચેક, કેપ્ચા, બેચ RPC, સ્ટ્રીમિંગ પુશ અને ડિટેક્શન ઇન્ટરફેસની ચકાસણી માટે સંપૂર્ણ એન્ડ ઇન્ટિગ્રેશન ટેસ્ટ ચલાવો:

```bash
moon test demo/app
```

## ઇન્ટરફેસ વિવરણી

- `DEFAULT_BODY_LIMIT`: ડિફૉલ્ટ રિક્વેસ્ટ બોડી બાઇટ સીમા, સ્થિરપણે 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: મેમરી કેપ્ચા સ્ટોરનો ઉપયોગ કરીને સંપૂર્ણ `@srv.Service` બનાવે છે; વૈધ લંબાઈનું સૉલ્ટ મૂલ્ય પૂરું પાડવામાં ન આવે તો સ્વચાલિત રીતે રેન્ડમ સૉલ્ટ બનાવે છે
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: કોઈપણ અમલીકરણ ધરાવતા `@captcha.Store` સ્ટોર બેકએન્ડનો ઉપયોગ કરીને રૂટિંગ સેવા બનાવે છે અને ક્રમશઃ હેલ્થ ચેક, જનરેટ કરેલા RPC રૂટ્સ તથા `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` માઉન્ટ કરે છે
- `reset_demo_state()`: ઉદાહરણના મેમરીમાં રહેલા ટુ-ડૂ સ્ટોરની સ્થિતિ રીસેટ કરે છે (ટેસ્ટ આઇસોલેશન માટે)
