# demo/app

Түрдүү платформаларга арналган толук стектеги мисалдык колдонмонун негизги роутердик конфигурациялоо пакети; Native жана Cloudflare Workers чөйрөлөрүндө иштөөнү колдойт.

Код генератору чыгарган `/todo` жана `/probe` RPC кызматтарын, `/health` ден соолукту текшерүү чекитин, басуу аркылуу капча текшерүүнү, түзмөк Cookie'лерин, сурам денесин чектөөнү, CORS'ту, чыныгы IP дарегин аныктоону жана байланыш логдоштуруу ортомчуларын бириктирет.

Мисалдык интерфейстердин аныктамаларын [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) жана [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) каталогдорунан, ал эми генерацияланган кодду [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) каталогунан караңыз.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Роутердик кызматты куруп, аны мейкин HTTP серверине байланыштырыңыз:

```moonbit
// Эс тутумдагы капча сактагычтын түп-негизи колдонуп кызмат экземплярын куруңуз
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Же ылайыкташтырылган капча сактагычын ачык түрдө берүүгө болот (мисалы, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Ден соолукту текшерүүнү, капчаны, топтомдук RPC'ни, агымдык илгерилетүүнү жана текшерүү интерфейсин текшерүү үчүн толук интеграциялык тестти иштетиңиз:

```bash
moon test demo/app
```

## Интерфейстердин түшүндүрмөсү

- `DEFAULT_BODY_LIMIT`: сурам денесинин кабыл алынган байттык чеги; туруктуу түрдө 1 MiB болуп белгиленет
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: эс тутумдагы капча сактагычын колдонуп толук `@srv.Service` кызматын курат; мыйзамдуу узундуктагы туз мааниси берилбесе, аны кокусунан генерациялайт
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` интерфейсин ишке ашырган каалаган сактагыч аркалыгы менен роутердик кызматты курат; ден соолукту текшерүүнү, генерацияланган RPC роутерлерин жана `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog` ортомчуларын кезеги менен байланыштырат
- `reset_demo_state()`: мисалдагы эс тутумдагы аткарыла турган иштер сактагычынын абалын кайра баштайт (тесттерди обочолоо үчүн)
