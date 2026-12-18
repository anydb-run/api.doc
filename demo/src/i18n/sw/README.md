# demo/app

Kifurushi cha msingi cha kuunganisha njia za programu ya mfano ya stack kamili kwa malengo mbalimbali, kinachounga mkono uendeshaji kwa Native na Cloudflare Workers.

Huinganisha huduma za RPC za `/todo` na `/probe` zilizotolewa na jenereta ya msimbo, ncha ya uchunguzi wa afya ya `/health`, captcha ya kutaka, Cookie ya kifaa, ukomo wa kiwango cha mwili wa ombi, CORS, uchambuzi wa IP halisi na middleware ya kumbukumbu za mnyororo.

Mielelezo ya kiolesura cha mfano inaonekana katika [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) na [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), huku msimbo uliozalishwa ukiwa katika [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Mfano wa matumizi

Ingiza katika `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Jenga huduma ya njia na uifungishe kwenye seva ya HTTP ya mwenyeji:

```moonbit
// Jenga mfano wa huduma kwa kutumia hifadhi ya kawaida ya ndani ya captcha
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Au ingiza wazi hifadhi binafsi ya captcha (kwa mfano @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Endesha majaribio ya ujumuishaji ya pande zote ili kuthibitisha uchunguzi wa afya, captcha, RPC ya kikundi, utoaji wa mtiririko na kiolesura cha utambuzi:

```bash
moon test demo/app
```

## Maelezo ya kiolesura

- `DEFAULT_BODY_LIMIT`: kikomo cha kawaida cha baiti za mwili wa ombi, kilichosadishwa kuwa 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: hujenga `@srv.Service` kamili kwa kutumia hifadhi ya ndani ya captcha; ikiwa salt yenye urefu halali haijatolewa, huzalishwa kwa nasibu kiotomatiki
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: hujenga huduma ya njia kwa kutumia sehemu yoyote ya nyuma ya hifadhi inayotekeleza `@captcha.Store`, kisha hufunga kwa mpangilio uchunguzi wa afya, njia za RPC zilizozalishwa, pamoja na `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` na `TraceLog`
- `reset_demo_state()`: hurekurua hali ya hifadhi ya kazi zilizopendwa iliyoko kwenye kumbukumbu ya ndani ya mfano (kwa ajili ya kutenganisha majaribio)
