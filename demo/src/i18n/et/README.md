# demo/app

Tuumaroutingu koostepakett üle sihtmärkide täispaki näidisrakendusele, mis toetab nii Native kui ka Cloudflare Workers keskkonda.

Integreerib koodigeneraatori loodud `/todo` ja `/probe` RPC-teenused, tervisekontrolli lõpppunkti `/health`, klõpsatusega CAPTCHA-seade, seadme küpsised, päringukeha piirangu, CORS-i, päris IP aadressi tuvastamise ning sidestiku logimise vahendprogrammid.

Näidisliidese määratlused asuvad aadressidel [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ja [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), genereeritud kood asub aadressil [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Kasutusnäide

Lisa `moon.pkg` faili:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Konfigureeri routingu teenus ja kinnita see võõrustaja HTTP-serverile:

```moonbit
// Konfigureeri teenuseinstants vaikimisi mälus CAPTCHA-seadete salvestamisega
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// või anna selgesõnaliselt üle kohandatud CAPTCHA-seadete salvestuse (näiteks @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Käivita täielik integratsioonitest, et kontrollida tervisekontrolli, CAPTCHA-seadete, hulgi-RPC-ide, voogedastuse ja sondi liidese toimimist:

```bash
moon test demo/app
```

## Liidese kirjeldus

- `DEFAULT_BODY_LIMIT`：päringukeha vaikimisi suuruse piirang baitides, fikseeritud väärtusega 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：loob mälus CAPTCHA-seadete salvestamise abil täieliku `@srv.Service` instantsi; kui sobiva pikkusega soola ei anta, genereeritakse see automaatselt juhuslikult
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：loob mis tahes `@captcha.Store` rakendusega salvestustaguse abil routingu teenuse ning kinnitab järjest tervisekontrolli, genereeritud RPC-routingu ning `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`：lähtestab näidisrakenduse mälus oleva ülesannete salvestuse oleku (kasutatakse testide isoleerimiseks)
