# demo/app

Kjernepakke for montering av ruter i eit fullstack-eksempel over fleire målplattformar, med støtte for køyring i Native og Cloudflare Workers.

Slår saman `/todo`- og `/probe`-RPC-tenestene som kodegeneratoren produserer, helsekontrollpunktet `/health`, klikk-captcha, einings-Cookie, begrensing av førespurnadsinnhald, CORS, utleiing av verkeleg IP og mellomvare for sporingslogg.

Eksempeldefinisjonar av grensesnitta finn du i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), medan den genererte koden ligg i [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bygg rutetenesta og fest han til verten sin HTTP-tenar:

```moonbit
// Bygg tenesteinstansen med standard captcha-lagring i minnet
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// eller overfør eksplisitt ein eigen captcha-lagring (til dømes @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Kjør heilplattform-integrasjonstestar for å verifisere helsekontroll, captcha, batch-RPC, straumsending og sonderingsgrensesnitt:

```bash
moon test demo/app
```

## Grensesnittskildring

- `DEFAULT_BODY_LIMIT`: standardgrense for førespurnadsinnhaldet i byte, fastsett til 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: bygg ein komplett `@srv.Service` med captcha-lagring i minnet; dersom ingen salt med gyldig lengd blir oppgjeven, blir ein tilfeldig salt generert automatisk
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: bygg rutetenesta med ein lagringsbackend som implementerer `@captcha.Store`. Fest i rekkjefølgje helsekontroll, dei genererte RPC-rutene og `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: tilbakestiller statusen for To-do-lagringa i minnet i eksempelen (brukt til å isolere testar)
