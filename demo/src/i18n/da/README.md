# demo/app

Pakken med den centrale routingssamling til en cross-platform fullstack-eksempelapplikation. Understøtter kørsel som både Native og Cloudflare Workers.

Integrerer de `/todo`- og `/probe`-RPC-tjenester, som kodegeneratoren producerer, samt sundhedskontrol-endpointet `/health`, klik-CAPTCHA, enhedscookies, requestbody-begrænsning, CORS, faktisk IP-fortolkning og requestkæde-logmiddleware.

Eksempler på grænsefladedefinitioner findes i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), genereret kode findes i [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Eksempel på brug

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Byg routningstjenesten og monter den på værtens HTTP-server:

```moonbit
// Byg tjenesteinstansen med standard CAPTCHA-lager i hukommelsen
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// eller angiv eksplicit et brugerdefineret CAPTCHA-lager (f.eks. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Kør en integreret test på tværs af alle ender for at verificere sundhedskontrol, CAPTCHA, batch-RPC, streamingpush og sondegrænsefladen:

```bash
moon test demo/app
```

## Grænsefladebeskrivelse

- `DEFAULT_BODY_LIMIT`: Standardgrænsen for requestbodyens størrelse i bytes, fastsat til 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Bygger en komplet `@srv.Service` med CAPTCHA-lager i hukommelsen; hvis der ikke angives en saltværdi med korrekt længde, genereres der automatisk en tilfældig værdi
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Bygger routningstjenesten med et vilkårligt lagerbackend, der implementerer `@captcha.Store`, og monterer i rækkefølge sundhedskontrol, de genererede RPC-ruter samt `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: Nulstiller statussen for To-do-lageret i hukommelsen i eksempelscenariet (anvendes til testisolering)
