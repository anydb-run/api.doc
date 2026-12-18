# demo/app

Jádrový balíček pro sestavení celostackové ukázkové aplikace s podporou běhu v Native i Cloudflare Workers.

Integruje služby RPC `/todo` a `/probe` vygenerované generátorem kódu, endpoint pro kontrolu stavu `/health`, klikací CAPTCHA, zařízeníové cookie, omezení velikosti těla požadavku, CORS, rozlišení skutečné IP a middleware pro protokolování trasování.

Definice ukázkových rozhraní najdete v [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), vygenerovaný kód pak v [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Sestavte routerovou službu a připojte ji k hostitelskému HTTP serveru:

```moonbit
// Sestavte instanci služby s výchozím úložištěm CAPTCHA v paměti
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Nebo explicitně předkejte vlastní úložiště CAPTCHA (například @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Spusťte integrované testy pro všechny platformy a ověřte kontrolu stavu, CAPTCHA, hromadné RPC, streamovací odesílání a sondovací rozhraní:

```bash
moon test demo/app
```

## Popis rozhraní

- `DEFAULT_BODY_LIMIT`: výchozí horní mez velikosti těla požadavku v bytech, pevně nastavená na 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: sestaví kompletní `@srv.Service` s úložištěm CAPTCHA v paměti; pokud není poskytnut solt správné délky, vygeneruje se náhodně
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: sestaví routerovou službu s libovolným backendem úložiště implementujícím `@captcha.Store` a postupně k ní připojí kontrolu stavu, vygenerované routy RPC a vrstvy `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` a `TraceLog`
- `reset_demo_state()`: resetuje stav úložiště úkolů v paměti používaného v ukázce (pro izolaci testů)
