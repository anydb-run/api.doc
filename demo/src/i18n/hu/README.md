# demo/app

A célplatformokon átívelő teljes veremű példaalkalmazás központi útvonal-összerakó csomagja, amely támogatja a Native és a Cloudflare Workers futtatókörnyezeteket.

Összegyűjti a kódgenerátor által előállított `/todo` és `/probe` RPC-szolgáltatásokat, az `/health` épségvizsgálati végpontot, valamint a kattintásos captcha, az eszközös cookie, a kéréstest-korlátozás, a CORS, a valós IP-cím feloldása és a kapcsolati naplózási middleware-eket.

A példa interfészdefiníciókról lásd: [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) és [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), a generált kódokról pedig: [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Használati példa

Importálás a `moon.pkg` fájlba:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Az útvonalas szolgáltatás létrehozása és a gazda HTTP-kiszolgálóhoz csatolása:

```moonbit
// A szolgáltatás példányának létrehozása az alapértelmezett memóriabeli captcha-tárolóval
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Vagy explicit módon átadható egy egyéni captcha-tároló (pl. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

A teljes végpontú integrációs tesztek futtatása az épségvizsgálat, a captcha, a tömeges RPC, a folyamatos továbbítás és a vizsgáló interfész ellenőrzésére:

```bash
moon test demo/app
```

## Interfészmagyarázat

- `DEFAULT_BODY_LIMIT`: A kéréstest alapértelmezett bájtkorlátja, rögzítve 1 MiB értékre
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Memóriabeli captcha-tárolóval hozza létre a teljes `@srv.Service` szolgáltatást; ha nem adnak meg megfelelő hosszúságú sót, automatikusan véletlenszerűt generál
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Bármely a `@captcha.Store` interfészt megvalósító tárolóháttérrel hozza létre az útvonalas szolgáltatást, és sorban csatolja az épségvizsgálatot, a generált RPC-útvonalakat, valamint a `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` és `TraceLog` middleware-eket
- `reset_demo_state()`: Visszaállítja a példa memóriabeli teendőtároló állapotát (tesztek elkülönítésére)
