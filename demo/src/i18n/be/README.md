# demo/app

Ключавы пакет зборкі маршрутаў для шматмэтавага поўнастэкавага прыкладнага праграмавання, які падтрымлівае запуск у Native і Cloudflare Workers.

Інтэгруе сэрвісы RPC `/todo` і `/probe`, сфарміраваныя генератарам кода, кантрольную кропку праверкі стану `/health`, а таксама праслойкі для клікальнага каптчы, кукаў прылады, абмежавання цел запытаў, CORS, вызначэння рэальнага IP і лагавання ланцужка.

Прыклад вызначэння інтэрфейсаў гл. у [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) і [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), згенераваны код — у [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Стварыце маршрутны сэрвіс і далучыце яго да хост-сервера HTTP:

```moonbit
// Стварыць асобнік сэрвісу з выкарыстаннем стандартнага сховішча каптчы ў памяці
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Або яўна перадаць карыстальніцкае сховішча каптчы (напрыклад, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Запусціце інтэграванае тэставанне для ўсіх канцаў, каб праверыць праверку стану, каптчу, пакетныя RPC, патокавыя паведамленні і інтэрфейс зондавання:

```bash
moon test demo/app
```

## Апісанне інтэрфейсаў

- `DEFAULT_BODY_LIMIT`: стандартны максімальны памер цела запыту ў байтах, фіксаваны на ўзроўні 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: стварае поўны `@srv.Service` з выкарыстаннем сховішча каптчы ў памяці; калі легальны соль даўжынёй не зададзены, ён генеруецца выпадковым чынам
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: стварае маршрутны сэрвіс з выкарыстаннем любой рэалізацыі сховішча `@captcha.Store` і паслядоўна далучае праверку стану, згенераваныя маршруты RPC, а таксама `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` і `TraceLog`
- `reset_demo_state()`: сцірае стан сховішча спісу спраў у памяці для прыкладу (выкарыстоўваецца для ізаляцыі тэстаў)
