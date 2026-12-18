# demo/app

Ang pangunahing route assembly package para sa cross-target na full-stack sample application, sumusuporta sa Native at Cloudflare Workers.

Pinagsasama ang `/todo` at `/probe` RPC service na galing sa code generator, ang health check endpoint na `/health`, click captcha, device cookie, request body rate limiting, CORS, pag-parse ng tunay na IP, at trace log middleware.

Tingnan ang [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) para sa sample na interface definition at [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); ang generated code ay nasa [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Halimbawa ng Paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Buuin ang route service at i-mount sa host HTTP server:

```moonbit
// Buuin ang service instance gamit ang default na memory-based captcha storage
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// O ipasa nang eksplisito ang custom captcha storage (hal. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Patakbuhin ang full-stack integration test para i-verify ang health check, captcha, batch RPC, streaming push, at probe interface:

```bash
moon test demo/app
```

## Mga Detalye ng Interface

- `DEFAULT_BODY_LIMIT`: Default na byte limit ng request body, nakatakda sa 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Bumubuo ng kumpletong `@srv.Service` gamit ang memory-based captcha storage; kung walang ibinigay na valid na haba ng salt, awtomatikong random na bibigyan ito
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Bumubuo ng route service gamit ang anumang storage backend na nagpapatupad ng `@captcha.Store`, at sunud-sunod na inu-mount ang health check, ang generated na RPC route, at ang `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: I-reset ang estado ng todo storage sa memory ng sample (ginagamit para sa test isolation)
