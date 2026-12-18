# demo/app

Kärnpaketet för routningskonfiguration i en fullstack-exempelapplikation som stöder körning både Native och med Cloudflare Workers.

Integrerar de `/todo`- och `/probe`-RPC-tjänster som genererats av kodgeneratorn, hälsokontrolländpunkten `/health`, klick-CAPTCHA, enhetscookies, begränsning av begäransbody, CORS, tolkning av verklig IP-adress samt middleware för spårningsloggar.

Se [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) och [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) för exempel på gränssnittsdefinitioner, och [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) för den genererade koden.

## Användningsexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bygg routningstjänsten och fäst den vid värdsystemets HTTP-server:

```moonbit
// Bygg en tjänsteinstans med standardlagring för CAPTCHA i minnet
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// eller ange explicit en anpassad lagring för CAPTCHA (till exempel @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Kör integrerade tester för hela stacken för att verifiera hälsokontroll, CAPTCHA, batch-RPC, strömmad push och sondgränssnitt:

```bash
moon test demo/app
```

## Gränssnittsbeskrivning

- `DEFAULT_BODY_LIMIT`: Standardgräns för begäransbody i byte, fastställd till 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Bygger en komplett `@srv.Service` med CAPTCHA-lagring i minnet. Om en salt med giltig längd inte anges genereras en slumpmässig.
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Bygger en routningstjänst med valfri lagringsbackend som implementerar `@captcha.Store`. Fäster i tur och ordning hälsokontroll, de genererade RPC-rutterna samt `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` och `TraceLog`.
- `reset_demo_state()`: Återställer tillståendet för att-göra-lagringen i minnet för exemplet (används för testisolering).
