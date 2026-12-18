# demo/app

Pecyn craidd cydosod fforddiannau ar gyfer ymchwil cymhwysiad all-stack ar draws targedau, sy'n cefnogi rhedeg ar Native a Cloudflare Workers.

Integreiddio gwasanaethau RPC `/todo` a `/probe` a gynhyrchir gan y cynhyrchydd cod, y pwyntiau derfynol iechyd `/health`, y mathlen clicio, Cwcisiau dyfeisiau, cyfyngu ar gyfrwng y gofyniad, CORS, dadansoddiad IP gwirioneddol a meddalwedd canolrwyd logio cysylltiad.

Gweler [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) a [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) am ddiffiniadau rhyngwyneb enghreifftiol, a [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) am y cod a gynhyrchir.

## Enghraifft defnydd

Yn `moon.pkg`, mewnbynnwch:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Crëwch y gwasanaeth fforddiannau a'ch ei glymu at y gweinydd HTTP gwesteiwr:

```moonbit
// Crëwch enghraifft y gwasanaeth gan ddefnyddio'r storio mathlen cof mewnol rhagosodedig
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Neu pasiwch yn benodol storio mathlen arferol (er enghraifft @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Rhedwch brofion integreiddio holl-dorff i wirio'r iechyd, y mathlen, RPC ar y cyd, ystumio llif a'r rhyngwyneb archwilio:

```bash
moon test demo/app
```

## Esboniad rhyngwyneb

- `DEFAULT_BODY_LIMIT`: y terfyn byciau arferol ar gyfrwng y gofyniad, wedi'i osod yn 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: crëwch `@srv.Service` cyflawn gan ddefnyddio storio mathlen cof mewnol; os nad yw gwerth halen o hyd dilys wedi'i darparu, cynhyrchir un ar hap yn awtomatig
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: crëwch y gwasanaeth fforddiannau gan ddefnyddio unrhyw waelod storio sy'n gweithredu `@captcha.Store`, a chlymu yn dilynol yr iechyd, y fforddiannau RPC a gynhyrchir, yn ogystal â `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` a `TraceLog`
- `reset_demo_state()`: ailosodwch statws storio'r rhestr tasgau yn y cof enghraifft (ar gyfer gwahaniaethu profion)
