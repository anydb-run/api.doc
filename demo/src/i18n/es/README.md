# demo/app

Paquete central de ensamblaje de rutas para una aplicación full-stack multiplataforma de ejemplo, compatible con entornos Native y Cloudflare Workers.

Integra los servicios RPC `/todo` y `/probe` generados por el generador de código, el punto de verificación de estado `/health`, el captcha de clic, las cookies de dispositivo, el límite de tasa del cuerpo de la solicitud, CORS, la resolución de la IP real y el middleware de registro de trazabilidad.

Para la definición de las interfaces de ejemplo, consulta [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) y [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); el código generado se encuentra en [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Ejemplos de uso

Importa en `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Crea el servicio de rutas y mántalo en el servidor HTTP anfitrión:

```moonbit
// Crea una instancia del servicio usando el almacenamiento predeterminado de captchas en memoria
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// O pasa explícitamente un almacenamiento de captchas personalizado (por ejemplo, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Ejecuta las pruebas de integración full-stack para verificar la comprobación de estado, el captcha, las llamadas RPC por lotes, las transmisiones en streaming y las interfaces de sondeo:

```bash
moon test demo/app
```

## Descripción de las interfaces

- `DEFAULT_BODY_LIMIT`: límite predeterminado de bytes para el cuerpo de la solicitud, fijado en 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: crea un `@srv.Service` completo usando el almacenamiento de captchas en memoria; si no se proporciona una sal con la longitud válida, se genera una aleatoriamente
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: crea un servicio de rutas usando cualquier backend de almacenamiento que implemente `@captcha.Store`, y monta sucesivamente la comprobación de estado, las rutas RPC generadas, así como `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` y `TraceLog`
- `reset_demo_state()`: restablece el estado del almacenamiento de tareas pendientes en memoria para la demostración (utilizado para aislar las pruebas)
