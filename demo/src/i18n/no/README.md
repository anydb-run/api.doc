# demo/app

Kjernepakke for ruteroppsett i fullstack-eksempelapplikasjonen som dekker flere mål, med støtte for både Native og Cloudflare Workers.

Integrerer `/todo`- og `/probe`-RPC-tjenestene generert av kodegeneratoren, helsekontrollendepunktet `/health`, klikk-CAPTCHA, enhets-Cookie, begrensning av forespørselsinnhold, CORS, oppløsning av ekte IP-adresse og mellomvare for sporingslogg.

Se eksempler på grensesnittdefinisjoner i [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) og [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), og generert kode i [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Bygg rutetjenesten og fest den til vertens HTTP-server:

```moonbit
// Bygg tjenesteinstansen med standard CAPTCHA-lagring i minnet
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// eller angi eksplisitt en tilpasset CAPTCHA-lagring (for eksempel @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Kjør integrasjonstester for alle plattformer for å verifisere helsekontroll, CAPTCHA, batch-RPC, strømoverføring og sonderingsgrensesnitt:

```bash
moon test demo/app
```

## Grensesnittbeskrivelse

- `DEFAULT_BODY_LIMIT`: Standardgrense for forespørselsinnhold i byte, fast satt til 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Bygger en komplett `@srv.Service` med CAPTCHA-lagring i minnet. Hvis det ikke oppgis et salt med gyldig lengde, genereres et tilfeldig automatisk
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Bygger rutetjenesten med en vilkårlig lagringsbackend som implementerer `@captcha.Store`, og monterer deretter helsekontroll, de genererte RPC-rutene samt `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` og `TraceLog` i rekkefølge
- `reset_demo_state()`: Tilbakestiller statusen for todo-lagringen i minnet i eksempelet (brukt for testisolering)
