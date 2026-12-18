# demo/app

Центральний пакет збирання маршрутизації універсального повністю функціонального прикладового застосунку, що підтримує запуск у Native та Cloudflare Workers.

Інтегрує RPC-сервіси `/todo` та `/probe`, сгенеровані генератором коду, ендпоінт перевірки працездатності `/health`, капчу за кліком, куки пристрою, обмеження швидкості тіла запиту, CORS, розпізнавання справжньої IP-адреси та проміжне програмне забезпечення для журналювання ланцюга викликів.

Приклади визначень інтерфейсів див. у [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) та [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), а згенерований код — у [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Приклад використання

Підключіть у `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Створіть маршрутизаційний сервіс і прикріпіть його до хостового HTTP-сервера:

```moonbit
// Створіть екземпляр сервісу з використанням стандартного сховища капчі в пам'яті
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Або явно передайте власне сховище капчі (наприклад, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Запустіть інтеграційне тестування для всіх платформ, щоб перевірити перевірку працездатності, капчу, пакетні RPC-запити, потокову передачу та ендпоінт зондування:

```bash
moon test demo/app
```

## Опис інтерфейсів

- `DEFAULT_BODY_LIMIT`: стандартна гранична кількість байтів для тіла запиту, фіксована на рівні 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: створює повний `@srv.Service` із використанням сховища капчі в пам'яті; якщо не надано солі належної довжини, вона генерується випадково
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: створює маршрутизаційний сервіс із використанням будь-якого бекенду сховища, що реалізує `@captcha.Store`, і послідовно прикріплює перевірку працездатності, згенеровані RPC-маршрути, а також `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp` і `TraceLog`
- `reset_demo_state()`: скидає стан сховища списку справ у пам'яті для прикладу (використовується для ізоляції тестів)
