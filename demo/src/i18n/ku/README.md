# demo/app

Pakêta sereke ya sazkirina rêçan ji bo sepana mînakî ya full-stack a pir-armanc, piştgirî dide xebitandina li ser Native û Cloudflare Workers.

Xizmetên RPC yên `/todo` û `/probe` yên ji aliyê çêkerê kodê ve hatine hilberandin, xala kontrola tenduristiyê ya `/health`, CAPTCHA-ya klîkê, Cookie-ya amûrê, sînordarkirina mezinahiya laşê daxwazê, CORS, şînkirina IP-ya rastîn û navgînîyên tomara zincîrê yek dike.

Pênaseyên mînakî yên API-yê li [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) û [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) ne; koda hilberandî li [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) e.

## Mînakên bikaranînê

Di `moon.pkg` de derxin:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Xizmeta rêçan ava bike û wê bi servera HTTP-ya mêzvan ve girêbide:

```moonbit
// Bi depoya bîrê ya standaryên CAPTCHA-ye instanceya xizmetê ava bike
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// An jî bi awayekî eşkere depoya xwe ya CAPTCHA-ye derbas bike (mînakî @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Testên entegrasyona hemû-alî bimeşîne da ku kontrola tenduristiyê, CAPTCHA, RPC-ya komî, şandina herikbar û API-ya tespîtê piştrast bike:

```bash
moon test demo/app
```

## Şiroveya API-yê

- `DEFAULT_BODY_LIMIT`: Sînorê standard ê byte-ên laşê daxwazê, bi awayekî sabît 1 MiB e
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: Bi depoya bîrê ya CAPTCHA-ye `@srv.Service`-eke temam ava dike; heke salt-ek bi dirêjahiya qanûnî neyê dayîn, bi awayekî xweber rasthatinî diafirîne
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: Bi her depoya paşîn a ku `@captcha.Store` pêk tîne xizmeta rêçan ava dike û bi rêzê kontrola tenduristiyê, rêçên RPC-yên hilberandî û `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` girêdide
- `reset_demo_state()`: Rewşa depoya karên mayî ya di bîra mînakê de ji nû ve saz dike (ji bo veqetandina testan)
