# demo/app

Клучен пакет за конфигурирање на рутинг за целосно-стек примерна апликација што работи на повеќе цели, со поддршка за Native и Cloudflare Workers.

Ги интегрира `/todo` и `/probe` RPC-сервисите генерирани од генераторот на код, крајната точка за проверка на здравјето `/health`, капча со кликнување, уредски колачиња, ограничување на големината на телото на барањето, CORS, разрешување на вистинската IP-адреса и среден софтвер за логирање на врската.

Дефинициите на примерните интерфејси се наоѓаат во [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), а генериранот код во [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Пример за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Конструирајте го рутинг-сервисот и приклучете го на домаќинскиот HTTP-сервер:

```moonbit
// Конструирајте инстанца на сервисот со стандардното мемориско складиште за капча
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Или експлицитно пр проследете сопствено складиште за капча (на пример @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Извршете ги интеграциските тестови за целата платформа за да ги проверите здравјето, капчата, групните RPC-барања, стримското испраќање и детекциските интерфејси:

```bash
moon test demo/app
```

## Опис на интерфејсите

- `DEFAULT_BODY_LIMIT`: стандардниот горен праг во бајти за телото на барањето, фиксиран на 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: конструира целосен `@srv.Service` со мемориско складиште за капча; ако не е наведена сол со валидна должина, автоматски се генерира случајна вредност
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: конструира рутинг-сервис со произволна имплементација на `@captcha.Store` и последователно ги приклучува проверката на здравјето, генерираните RPC-рути и `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: го ресетира состојбата на мемориското складиште за задачи во примерот (за изолација при тестирање)
