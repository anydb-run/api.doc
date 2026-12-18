# demo/app

Основният пакет за конфигуриране на маршрути на мултицелна пълен-стек примерна апликация, поддържащ изпълнение в Native и Cloudflare Workers.

Интегрира RPC услугите `/todo` и `/probe`, генерирани от кодогенератора, крайната точка за проверка на състоянието `/health`, капча за кликване, бисквитки за устройства, ограничаване на размера на телата на заявките, CORS, разрешаване на реалния IP и междинен софтуер за логване на веригата.

Примерните определения на интерфейсите са в [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), а генерианият код — в [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Пример за използване

Внесете в `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Създайте маршрутизиращата услуга и я монтирайте към хост HTTP сървъра:

```moonbit
// Създайте екземпляр на услугата с хранилище за капчи по подразбиране в паметта
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Или явно предоставете собствено хранилище за капчи (например @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Стартирайте интеграционни тестове, за да проверите проверката на състоянието, капчата, пакетните RPC, потоковото изпращане и интерфейса за сондиране:

```bash
moon test demo/app
```

## Описание на интерфейсите

- `DEFAULT_BODY_LIMIT`: горна граница по подразбиране за размера на тялото на заявката в байтове, фиксирана на 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: създава пълен `@srv.Service` с хранилище за капчи в паметта; ако не е предоставена сол с валидна дължина, генерира се случайна стойност
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: създава маршрутизираща услуга с произволен бекенд за хранилище, реализиращ `@captcha.Store`, и последователно монтира проверката на състоянието, генерираните RPC маршрути, както и `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` и `TraceLog`
- `reset_demo_state()`: нулира състоянието на хранилището за задачите в паметта на примера (за изолиране на тестовете)
