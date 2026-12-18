# demo/app

Pacchetto centrale per l'assemblaggio del routing dell'applicazione full-stack multi-target di esempio, compatibile con runtime Native e Cloudflare Workers.

Integra i servizi RPC `/todo` e `/probe` generati dal code generator, l'endpoint di health check `/health`, il captcha cliccabile, i cookie del dispositivo, il rate limiting del corpo della richiesta, CORS, la risoluzione dell'IP reale e i middleware per i log di tracciamento.

Per la definizione delle interfacce di esempio, consultare [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) e [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); per il codice generato, consultare [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Esempio di utilizzo

Importare in `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Costruire il servizio di routing e montarlo sul server HTTP host:

```moonbit
// Costruire l'istanza del servizio utilizzando l'archiviazione predefinita del captcha in memoria
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Oppure passare esplicitamente un'archiviazione personalizzata per il captcha (ad esempio @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Eseguire i test di integrazione per verificare l'health check, il captcha, le chiamate RPC batch, il push in streaming e l'interfaccia di probing:

```bash
moon test demo/app
```

## Descrizione delle interfacce

- `DEFAULT_BODY_LIMIT`: limite massimo predefinito per il corpo della richiesta in byte, fissato a 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: costruisce un `@srv.Service` completo utilizzando l'archiviazione del captcha in memoria; se non viene fornito un salt di lunghezza valida, ne genera uno casuale automaticamente
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: costruisce il servizio di routing utilizzando un backend di archiviazione che implementa `@captcha.Store`, montando in sequenza l'health check, i routing RPC generati, nonché `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` e `TraceLog`
- `reset_demo_state()`: ripristina lo stato dell'archiviazione in memoria delle attività da fare per l'esempio (utilizzato per l'isolamento dei test)
