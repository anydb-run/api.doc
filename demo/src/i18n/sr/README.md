# demo/app

Кључни пакет за постављање рута основне мулти-циљне пуне-стекове примерне апликације, подржава рад у Native и Cloudflare Workers окружењима.

Обједињује RPC сервисе `/todo` и `/probe` које генерише генератор кода, крајњу тачку за проверу здравља `/health`, клик-капчу, уређајске колачиће, ограничење величине тела захтева, CORS, решавање стварне IP адресе и средњеслојне компоненте за евидентирање ланца позива.

Дефиниције примерних интерфејса погледајте у [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), генерисани код у [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Пример употребе

Увести у `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Изградити рутни сервис и прикључити га на хостовани HTTP сервер:

```moonbit
// Изградити инстанцу сервиса користећи подразумевано меморијско складиште за капчу
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Или експлицитно пренети сопствено складиште за капчу (нпр. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Покренути свеобухватне интеграционе тестове ради провере здравствене провере, капче, групних RPC позива, стриминг обавештења и интерфејса за детекцију:

```bash
moon test demo/app
```

## Опис интерфејса

- `DEFAULT_BODY_LIMIT`: подразумевана горња граница величине тела захтева у бајтовима, фиксно 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: изграђује потпун `@srv.Service` користећи меморијско складиште за капчу; ако није наведена соли одговарајуће дужине, насумично се генерише
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: изграђује рутни сервис користећи било коју позадину за складиштење која реализује `@captcha.Store`, редом прикључује проверу здравља, генерисане RPC руте те `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` и `TraceLog`
- `reset_demo_state()`: ресетује стање складишта задатака у меморији примера (користи се за изолацију тестова)
