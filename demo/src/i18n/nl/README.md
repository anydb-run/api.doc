# demo/app

Het kernpakket voor routerconfiguratie van een full-stack voorbeeldapplicatie voor meerdere doeleinden, met ondersteuning voor Native en Cloudflare Workers.

Integreert de door de codegenerator gegenereerde `/todo`- en `/probe`-RPC-services, het healthcheck-eindpunt `/health`, click-captcha, apparaatcookies, request-body-limiet, CORS, echte IP-resolutie en middleware voor trace-logboek.

Zie [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) en [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) voor de voorbeeldinterface-definities, en [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) voor de gegenereerde code.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bouw de router-service en koppel deze aan de host-HTTP-server:

```moonbit
// Bouw een service-instantie met de standaard in-memory captcha-opslag
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Of geef expliciet een aangepaste captcha-opslag op (bijv. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Voer end-to-end integratietests uit om healthcheck, captcha, batch-RPC, streamende push en de probe-interface te verifiëren:

```bash
moon test demo/app
```

## Interfacebeschrijving

- `DEFAULT_BODY_LIMIT`: standaard limiet voor de request body in bytes, vastgesteld op 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: bouwt een volledige `@srv.Service` met in-memory captcha-opslag; als geen salt van geldige lengte wordt meegegeven, wordt er automatisch een willekeurige gegenereerd
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: bouwt een router-service met een willekeurige opslag-backend die `@captcha.Store` implementeert, en koppelt achtereenvolgens de healthcheck, de gegenereerde RPC-routes en `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: reset de status van de in-memory todo-opslag in het voorbeeld (voor testisolatie)
