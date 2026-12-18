# demo/app

An phacáiste lárnach chun bealaí a chur le chéile don fheidhmchlár samplach iomlán-stack tras-thonnscuir, ag tacú le feidhmiú ar Native agus ar Cloudflare Workers.

Comhtháthaíonn sé na seirbhísí RPC `/todo` agus `/probe` a ghineann an gineadóir cód, an pointe deiridh sláinte `/health`, an deimhniú cliceáil, Cookie an ghléis, teorainn ráta an chomhaid iarratais, CORS, anailís IP fíor agus meánbhreisithe logála an tslabhra.

Féach [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) agus [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) le haghaidh sainmhínithe samplacha ar na comhéadain, agus [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) le haghaidh an chód a ghintear.

## Sampla úsáide

Cuir isteach é in `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Tóg an tseirbhís bealaí agus nasc í leis an bhfreastalaí HTTP óstach:

```moonbit
// Tóg sampla seirbhíse ag úsáid stóráil réamhshocraithe deimhnithe cuimhne
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Nó cuir isteach go sainráite stóráil saincheaptha deimhnithe (mar shampla @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Foirceann tástálacha comhtháite an fhoirceann iomláin chun an tseirbhís sláinte, an deimhniú, RPC mórthimpeall, seoladh srutha agus an comhéadan brath a dheimhniú:

```bash
moon test demo/app
```

## Míniú ar na comhéadain

- `DEFAULT_BODY_LIMIT`: an teorainn bhunaidh byte don chomhad iarratais, socraithe go buan ag 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: tóg `@srv.Service` iomlán ag úsáid stóráil deimhnithe cuimhne; mura soláthraítear saillte le fad dleathach, ginteann sé saillte randamach go huathoibríoch
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: tóg seirbhís bealaí ag úsáid aon chúlra stórála a chomhlíonann `@captcha.Store`; nasc an tseirbhís sláinte, bealaí RPC a ghintear, agus `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` go seicheamhach
- `reset_demo_state()`: athshocraigh staid stórála na liostaí le déanamh sa chuimhne samplach (le haghaidh scaradh tástála)
