# demo/app

Төрле максат платформалары өчен тулы стеклы үрнәк кушымтаның төп маршрутлаштыру җыелма пакеты, Native һәм Cloudflare Workers шартларында эшләүне хуплый.

Код генераторы тарафыннан чыгарылган `/todo` һәм `/probe` RPC-хезмәтләрен, сәламәтлек тикшерүе `/health` очырын, басма капча тикшерүен, җайланма кукиларын, сорау тәненә лимит кертүне, CORSны, чын IP-адресны ачыклауны һәм бәйләнеш логларын эшкәртүче уртачылларны үз эченә ала.

Үрнәк интерфейс билгеләмәләре өчен [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) һәм [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe) каталогларына, генерацияләнгән код өчен [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen) каталогына карагыз.

## Куллану үрнәге

`moon.pkg` файлына кертегез:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Маршрутлаштыру хезмәтен төзегез һәм аны эшкәртүче HTTP-серверга бәйләгез:

```moonbit
// Стандарт хәмер өстендәге капча саклагычыны кулланып хезмәт экземплярын төзегез
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Яисә үзгәртелгән капча саклагычыны ачыктан-ачык тапшырыгыз (мәсәлән, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Сәламәтлек тикшерүен, капчаны, күпләп RPC, агымлы җибәрү һәм зондлау интерфейсларын тикшерү өчен тулы платформалы интеграция сынауларын эшләтегез:

```bash
moon test demo/app
```

## Интерфейслар аңлатмасы

- `DEFAULT_BODY_LIMIT`: сорау тәненең стандарт байтлар буенча максималь күләме, 1 MiB итеп ныгытылган
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: хәмер өстендәге капча саклагычыны кулланып тулы `@srv.Service` төзи; законлы озынлыктагы тоз кыйммәте бирелмәсә, ул автоматик рәвештә очраклы рәвештә генерацияләнә
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: `@captcha.Store` интерфейсын тормышка ашырган теләсә нинди саклау аркасын кулланып маршрутлаштыру хезмәтен төзи; чиратлап сәламәтлек тикшерүен, генерацияләнгән RPC-маршрутларын, шулай ук `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` һәм `TraceLog` уртачылларын бәйли
- `reset_demo_state()`: үрнәкнең хәмерендәге эшләр исемлеген саклау торышын яңадан башлап җибәрә (сынауларда изоляция өчен кулланыла)
