# demo/app

Paketi qendror i montimit të rrugëtimeve për aplikacionin shembullor full-stack ndër-shënjestër, që mbështet ekzekutimin në Native dhe Cloudflare Workers.

Integron shërbimet RPC `/todo` dhe `/probe` të gjeneruara nga gjeneratori i kodit, pikën e kontrollit të shëndetit `/health`, CAPTCHA-n me klikim, Cookie-t e pajisjes, kufizimin e trupit të kërkesës, CORS-in, analizimin e IP-së reale dhe middleware-in e regjistrimit të zinxhirit.

Përkufizimet e ndërfaqeve shembullore shihen në [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) dhe [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), kodi i gjeneruar shihet në [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Shembull përdorimi

Importojeni në `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Ndërtoni shërbimin e rrugëtimeve dhe lidhni me serverin mikpritës HTTP:

```moonbit
// Ndërtoni një instancë shërbimi duke përdorur ruajtjen parazgjedhëse të CAPTCHA-s në memorie
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Ose kaloni qartë një ruajtje të personalizuar të CAPTCHA-s (p.sh. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Ekzekutoni testet e integruara të të gjitha skajeve për të verifikuar kontrollin e shëndetit, CAPTCHA-n, RPC-në në grup, dërgimin rrjedhës dhe ndërfaqen e zbulimit:

```bash
moon test demo/app
```

## Shpjegim i ndërfaqeve

- `DEFAULT_BODY_LIMIT`: kufiri parazgjedhës i byte-ve të trupit të kërkesës, i fiksuar në 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: ndërton një `@srv.Service` të plotë duke përdorur ruajtjen e CAPTCHA-s në memorie; nëse nuk sigurohet një kripë me gjatësi të vlefshme, ajo gjenerohet rastësisht
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: ndërton shërbimin e rrugëtimeve duke përdorur çdo backend ruajtjeje që implementon `@captcha.Store`; lidh radhazi kontrollin e shëndetit, rrugëtimet RPC të gjeneruara si dhe `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: rishet gjendjen e ruajtjes së detyrave në memorie të shembullit (përdoret për izolimin e testeve)
