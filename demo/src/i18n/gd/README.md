# demo/app

Pacadh rathaid cridheleach airson aplacaid iomlan-thaobhach eisimpleir a tha a' dol thar targaidhean, a' toirt taic do ghnìomhachd an dà chuid ann an Native agus Cloudflare Workers.

Tha e a' co-aonadh seirbheisean RPC `/todo` agus `/probe` a chaidh a chruthachadh le gineadair-còd, an t-ionad sgrùdaidh slàinte `/health`, dearbhadh-cligeadh, Cookie inneal, cuingealachadh luaths bodhaig iarrtais, CORS, mìneachadh IP fìor, agus meadhan-bhàraichean logadh slighe.

Faic [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) agus [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) airson mìneachadh nan eadar-aghaidhean eisimpleir, agus [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) airson a' chòd a chaidh a ghineadh.

## Eisimpleir cleachdaidh

Thoir a-steach e ann am `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Tog an t-seirbheis rathaid agus ceangail i ri frithealaiche HTTP an àrainne:

```moonbit
// Tog earrann na seirbheise le stòr-cuideim dearbhaidh in-chuimhne mar bhun-roghainn
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// No cuir a-steach stòr dearbhaidh gnàthaichte gu soilleir (mar eisimpleir @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Cuir deuchainnean co-aonaidh iomlan an gnìomh gus an sgrùdadh slàinte, an dearbhadh-cligeadh, RPC bulk, putadh sruthach, agus an t-eadar-aghaidh sgrùdaidh a dhearbhadh:

```bash
moon test demo/app
```

## Mìneachadh eadar-aghaidh

- `DEFAULT_BODY_LIMIT`: an crìoch bhunaiteach air bytes bodhaig iarrtais, stèidhichte gu seasmhach aig 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: tog `@srv.Service` coileanta le stòr-cuideim dearbhaidh in-chuimhne; mura tèid salt le fad iomchaidh a thoirt seachad, thèid salt air thuaiream a ghineadh gu fèin-obrachail
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: tog seirbheis rathaid le taic-stòir sam bith a choileanas `@captcha.Store`, agus ceangail an t-ionad sgrùdaidh slàinte, rathaidean RPC a chaidh a ghineadh, agus `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, agus `TraceLog` ann an òrdugh
- `reset_demo_state()`: ath-shuidhich staid stòraidh nan gnothaichean ri dhèanamh ann an cuimhne an eisimpleir (airson sgaradh deuchainnean)
