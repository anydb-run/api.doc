# demo/app

The core routing assembly package for the cross-target full-stack example app, supporting Native and Cloudflare Workers runtimes.

Integrates the `/todo` and `/probe` RPC services produced by the code generator, the `/health` health-check endpoint, click captcha, device cookies, request body rate limiting, CORS, real IP resolution, and trace logging middleware.

See the example API definitions at [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) and [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), and the generated code at [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Usage

Import in `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Build the routing service and mount it on the host HTTP server:

```moonbit
// Build the service instance with the default in-memory captcha store
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Or explicitly pass a custom captcha store (e.g., @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Run the cross-platform integration tests to verify health checks, captcha, batch RPC, streaming push, and probe endpoints:

```bash
moon test demo/app
```

## API Reference

- `DEFAULT_BODY_LIMIT`: The default request body size limit in bytes, fixed at 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Builds a complete `@srv.Service` with the in-memory captcha store; a random salt is generated automatically when no valid-length salt is provided
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Builds the routing service using any storage backend that implements `@captcha.Store`, mounting health checks, generated RPC routes, and the `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, and `TraceLog` middleware in sequence
- `reset_demo_state()`: Resets the in-memory todo store state of the demo (for test isolation)
