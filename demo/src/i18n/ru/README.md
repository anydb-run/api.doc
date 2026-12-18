# demo/app

Пакет для сборки основных маршрутов полностекового прикладного примера, поддерживающий выполнение в Native и Cloudflare Workers.

Интегрирует сгенерированные генератором кода RPC-сервисы `/todo` и `/probe`, эндпоинт проверки состояния `/health`, капчу для кликов, куки устройства, ограничение размера тела запроса, CORS, определение реального IP и мидлвар для логирования трассировки.

Определения примеров интерфейсов см. в [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) и [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), сгенерированный код — в [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Соберите маршрутизатор и привяжите его к хостовому HTTP-серверу:

```moonbit
// Создайте экземпляр сервиса с использованием хранилища капчи в памяти по умолчанию
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Или явно передайте пользовательское хранилище капчи (например, @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Запустите сквозное интеграционное тестирование для проверки эндпоинта состояния, капчи, пакетных RPC, потоковых уведомлений и интерфейса зондирования:

```bash
moon test demo/app
```

## Описание интерфейсов

- `DEFAULT_BODY_LIMIT`：максимальный размер тела запроса по умолчанию, фиксированно установлен в 1 МиБ
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`：создаёт полный `@srv.Service` с использованием хранилища капчи в памяти; если не указана соль допустимой длины, она генерируется случайным образом
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`：создаёт маршрутизатор с использованием любого бэкенда хранилища, реализующего `@captcha.Store`, и последовательно привязывает проверку состояния, сгенерированные RPC-маршруты, а также `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`：сбрасывает состояние хранилища задач в памяти для примера (используется для изоляции тестов)
