# demo/app

La centra pakaĵo por kunmeti rutadon de interscela tutskala ekzempla aplikaĵo; subtenas funkciadon sub Native kaj Cloudflare Workers.

Integras la RPC-servojn `/todo` kaj `/probe` produktitajn de la kodgenerilo, la sanekzamenan finpunkton `/health`, la klakan kAPTCHA-n, la aparatan kukon, la petokorpan limigon, CORS, la rezolviadon de vera IP kaj la sekvolajn mezanĝilojn.

La difinoj de ekzemplaj interfacoj troviĝas en [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) kaj [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe); la generita kodo troviĝas en [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Konstruu la rutaservon kaj montu ĝin al la gastiga HTTP-servero:

```moonbit
// Konstruu servoinstancon per la defaŭlta memoria kAPTCHA-stokado
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Aŭ eksplicite transdonu propran kAPTCHA-stokadon (ekz. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Ekzekutu ĉiuncelan integran teston por kontroli sanekzamenon, kAPTCHA-on, amasan RPC-on, fluigan puŝadon kaj sondan interfacon:

```bash
moon test demo/app
```

## Priskribo de interfacoj

- `DEFAULT_BODY_LIMIT`：la defaŭlta maksimuma bajta limo de la petokorpo, fiksita je 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：konstruas kompletan `@srv.Service` per memoria kAPTCHA-stokado; se salo de valida longo ne estas donita, ĝi aŭtomate hazardiĝas
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：konstruas rutaservon per ajna stokada backendo efektiviganta `@captcha.Store`, kaj sinsekve montas la sanekzamenon, la generitajn RPC-rutojn kaj `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`：restarigas la staton de la enmemora stoko de taskoj en la ekzemplo (por testa izolo)
