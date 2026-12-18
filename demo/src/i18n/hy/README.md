# demo/app

Գերաբավականական ամբողջական կապակտի օրինակային հավելվածի հիմնական ուղեգծման փաթեթը, որն աջակցում է Native և Cloudflare Workers միջավայրերում աշխատելուն։

Միավորում է կոդի գեներատորի ստեղծած `/todo` և `/probe` RPC ծառայությունները, առողջության ստուգման `/health` կետը, սեղմման հաստատման կոդը, սարքի Cookie-ն, հարցման մարմնի սահմանափակումը, CORS-ը, իրական IP-ի վերլուծությունը և կապի լոգավորման միջնորդները։

Օրինակային ինտերֆեյսի սահմանումները տես [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) և [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) հասցեներում, իսկ գեներացված կոդը՝ [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) հասցեում։

## Օգտագործման օրինակ

`moon.pkg` ֆայլում ներմուծեք՝

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Ստեղծեք ուղեգծման ծառայությունը և կցեք այն հյուրընկալ HTTP սերվերին՝

```moonbit
// Օգտագործեք լռելյայն հիշողային հաստատման կոդի պահոցը ծառայության օրինակ ստեղծելու համար
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Կամ հստակ փոխանցեք հաստատման կոդի ինքնավար պահոց (օրինակ՝ @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Գործարկեք ամբողջական կողմերի ինտեգրված թեստերը՝ ստուգելու առողջության ստուգումը, հաստատման կոդը, խմբային RPC-ները, հոսքային հրապարակումները և հայտնաբերման ինտերֆեյսը՝

```bash
moon test demo/app
```

## Ինտերֆեյսի նկարագրություն

- `DEFAULT_BODY_LIMIT`․ հարցման մարմնի բայթերի լռելյայն առավելագույն սահմանաչափը՝ հաստատուն 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`․ հիշողության մեջ հաստատման կոդի պահոցի միջոցով ստեղծում է ամբողջական `@srv.Service`, իսկ օրինական երկարությամբ աղ արժեք չտրամադրելու դեպքում ապա զգուշացնում է պատահականորեն
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`․ `@captcha.Store` իրականացնող ցանկացած պահոցային հենքի միջոցով ստեղծում է ուղեգծման ծառայություն և հերթականությամբ կցում է առողջության ստուգումը, գեներացված RPC ուղեգծերը, ինչպես նաև `CaptchaLayer`-ը, `CookieI`-ը, `BodyLimit`-ը, `Cors`-ը, `RealIp`-ը և `TraceLog`-ը
- `reset_demo_state()`․ վերականգնում է օրինակի հիշողության մեջ գտնվող կատարվելիք գործերի պահոցի վիճակը (օգտագործվում է թեստերի մեկուսացման համար)
