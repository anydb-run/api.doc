# demo/app

Helburu anitzetako stack osoetako adibide-aplikazio baten erouteratze-nukleoaren paketea; Native eta Cloudflare Workers plataformetan exekutatzea onartzen du.

Kodesortzaileak sortutako `/todo` eta `/probe` RPC zerbitzuak, osasun-egiaztapeneko `/health` amaiera-puntua, klik-bidekako CAPTCHAa, gailuaren cookie-ak, eskaeren gorputzaren limitazioa, CORS, benetako IPren deskonposizioa eta kate-log-middlewareak integratzen ditu.

Adibideko interfazeen definizioak [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) eta [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) baliabideetan ikus daitezke; sortutako kodea [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) baliabidean dago.

## Erabilera-adibidea

`moon.pkg` fitxategian sartu:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Sortu erouteratze-zerbitzua eta muntatu hamaika HTTP zerbitzarian:

```moonbit
// Eraiki zerbitzuaren instancia lehenetsitako memoria barruko CAPTCHA biltegiratzea erabiliz
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Edo eman argi CAPTCHA biltegiratze pertsonalizatua (adib. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Exekutatu mutur guztietako integrazio-probak osasun-egiaztapena, CAPTCHAa, RPC multzoa, fluxu-bultzak eta detekzio-interfazea egiaztatzeko:

```bash
moon test demo/app
```

## Interfazeen deskribapena

- `DEFAULT_BODY_LIMIT`: eskaeren gorputzaren byte kopuruaren gehieneko muga lehenetsia; 1 MiB-tan finkatuta
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: memoria barruko CAPTCHA biltegiratzea erabiliz `@srv.Service` osoa sortzen du; luzera legezkoko gatza eman ezean, ausaz sortzen du bat
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` inplementatzen duen edozein biltegiratze-atzealde erabiliz erouteratze-zerbitzua sortzen du; hurrenez hurren muntzatzen ditu osasun-egiaztapena, sortutako RPC erouterak eta `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: adibideko memoria barruko egiteko-zerrendaren biltegiratze-egoera berrezartzen du (probak isolatzeko)
