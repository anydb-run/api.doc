# demo/app

Paquet central d'assemblatge de rutes per a l'aplicació d'exemple full-stack multiobjectiu, compatible amb entorns Native i Cloudflare Workers.

Integra els serveis RPC `/todo` i `/probe` generats pel generador de codi, el punt final de comprovació d'estat `/health`, el captcha de clic, les cookies de dispositiu, la limitació de la mida del cos de la sol·licitud, CORS, la resolució de la IP real i el middleware de registre de traçabilitat.

Per a la definició de les interfícies d'exemple, consulteu [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) i [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); el codi generat es troba a [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Construïu el servei de rutes i muntatgeu-lo al servidor HTTP host:

```moonbit
// Construeix una instància del servei utilitzant l'emmagatzematge de captcha per defecte en memòria
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// O passa explícitament un emmagatzematge de captcha personalitzat (per exemple, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Executa proves d'integració full-stack per verificar la comprovació d'estat, el captcha, les RPC per lots, les emissions en flux i les interfícies de sondeig:

```bash
moon test demo/app
```

## Descripció de les interfícies

- `DEFAULT_BODY_LIMIT`: límit màxim per defecte del cos de la sol·licitud en bytes, fixat en 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: construeix un `@srv.Service` complet utilitzant l'emmagatzematge de captcha en memòria; si no es proporciona una sal de longitud vàlida, se'n genera una aleatòria automàticament
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: construeix el servei de rutes utilitzant qualsevol backend d'emmagatzematge que implementi `@captcha.Store`, i hi munta successivament la comprovació d'estat, les rutes RPC generades i `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` i `TraceLog`
- `reset_demo_state()`: reinicia l'estat de l'emmagatzematge de tasques pendents en memòria de l'exemple (utilitzat per aïllar les proves)
