# demo/app

Pagrindinis universalios visos krūtos pavyzdinės programos maršrutų konfigūravimo paketas, palaikantis Native ir Cloudflare Workers aplinkas.

Integruoja kodo generatoriaus sukurtas `/todo` ir `/probe` RPC paslaugas, sveikatos patikros galinį tašką `/health`, spaudo CAPTCHA, įrenginio slapukus, užklausos kūno dydžio apribojimą, CORS, tikrojo IP nustatymą ir grandinės žurnalo tarpinį sluoksnį.

Pavyzdinė sąsajos apibrėžimas žr. [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) ir [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), sugeneruotas kodas žr. [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Naudojimo pavyzdys

Įtraukite `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Sukurkite maršrutų paslaugą ir prijunkite ją prie pagrindinio HTTP serverio:

```moonbit
// Sukurkite paslaugos instanciją naudodami numatytąją atminties CAPTCHA saugyklos backendą
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// arba aiškiai perduokite pasirinktinę CAPTCHA saugyklos backendą (pvz., @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Paleiskite visos krūtos integracinį testą, kad patikrintumėte sveikatos patikrą, CAPTCHA, masines RPC operacijas, srautinį siuntimą ir zondavimo sąsają:

```bash
moon test demo/app
```

## Sąsajos aprašymas

- `DEFAULT_BODY_LIMIT`: numatytasis užklausos kūno dydžio apribojimas baitais, fiksuotas 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: sukuria pilnavertę `@srv.Service` naudodamas atminties CAPTCHA saugyklos backendą; jei nepateikiama tinkamo ilgio druska, ji sugeneruojama atsitiktinai
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: sukuria maršrutų paslaugą naudodama bet kurį `@captcha.Store` įgyvendinančią saugyklos backendą ir nuosekliai prijungia sveikatos patikrą, sugeneruotus RPC maršrutus bei `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: atnaujina pavyzdinėje atmintyje esančią užduočių saugyklos būseną (naudojama testavimo izoliacijai)
