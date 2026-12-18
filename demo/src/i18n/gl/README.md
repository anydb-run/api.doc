# demo/app

Paquete central de montaxe de rutas para unha aplicación de exemplo full-stack multi-destino, compatible coas execucións en Native e Cloudflare Workers.

Integra os servizos RPC `/todo` e `/probe` xerados polo xerador de código, o punto de verificación de saúde `/health`, o captcha de clic, as cookies de dispositivo, a limitación de caudal do corpo das solicitudes, CORS, a resolución do IP real e o middleware de rexistros de traxectoria.

As definicións de exemplo das interfaces atópanse en [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) e [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); o código xerado, en [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Exemplo de uso

Engade o seguinte en `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Constrúe o servizo de rutas e móntao no servidor HTTP anfitrión:

```moonbit
// Constrúe a instancia do servizo usando o almacenamento predeterminado de captchas en memoria
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Ou pasa explicitamente un almacenamento de captchas personalizado (por exemplo, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Executa as probas de integración full-stack para verificar a comprobación de saúde, os captchas, as RPC por lotes, as emisións en fluxo e as interfaces de sondeo:

```bash
moon test demo/app
```

## Descrición das interfaces

- `DEFAULT_BODY_LIMIT`: límite predeterminado de bytes para o corpo da solicitude, fixado en 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: constrúe un `@srv.Service` completo usando o almacenamento de captchas en memoria; se non se proporciona unha sal de lonxitude válida, xérase unha aleatoriamente
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: constrúe o servizo de rutas usando calquera backend de almacenamento que implemente `@captcha.Store` e monta sucesivamente a comprobación de saúde, as rutas RPC xeradas e `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` e `TraceLog`
- `reset_demo_state()`: restablece o estado do almacenamento de tarefas pendentes en memoria do exemplo (usado para illar as probas)
