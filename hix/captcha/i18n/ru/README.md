# hix/captcha

Посредник для капчи с выбором и инкапсуляция линейного протокола для RPC-сервера `hix`.

После подключения HTTP-маршрутизирующего посредника автоматически обрабатывает отправку заданий по `POST /captcha`, а при вызове `extract_captcha` в функции обработки RPC декодирует координаты кликов пользователя из расширенной полезной нагрузки пакетного запроса, вызывает базовую проверку и при ошибке или отсутствии данных автоматически отправляет новое задание и кадр состояния `Captcha`.

Базовый движок капчи на частицах см. в [captcha](https://github.com/anydb-run/api/tree/main/captcha), хранилище семян без сохранения состояния на основе Valkey/Redis — в [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Подключите посредник капчи и извлекайте проверку на защищённых RPC-точках:

```moonbit
// Инициализируйте экземпляр базовой капчи и подключите посредник (по умолчанию слушает POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Внутри RPC-интерфейса, требующего проверки «человек против машины», вызовите извлекающий обработчик
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Описание интерфейсов

### Посредник и извлекающий обработчик

- `DEFAULT_CAPTCHA_PATH`: путь маршрута генерации задания по умолчанию — `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: максимальный допустимый размер расширенной полезной нагрузки с ответом в кликах в байтах
- `CaptchaLayer(cap, path?)`: реализует `@srv.Layer`, перехватывает `POST <path>`, возвращает задание в кодировке `icode` и устанавливает `Cache-Control: no-store`, а также внедряет бэкенд проверки для последующих RPC-обработчиков
- `Captcha()`: тип-маркер успешной проверки капчи
- `extract_captcha(ctx)`: декодирует ответ в кликах из `ctx.captcha_answer()` и выполняет проверку (в рамках одной партии проверка выполняется только один раз); при отсутствии ответа или ошибке генерирует новое задание и выбрасывает `Status(Captcha, ...)` с закодированной полезной нагрузкой

### Вспомогательные средства для линейного протокола и кодирования

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: тип-обёртка для семени капчи фиксированной длины 16 байт
- `WireKind` / `WireRound` / `WireChallenge`: структуры линейного протокола для заданий, согласованные с фронтендным `Captcha.hix`; поддерживают `icode_encode()` и `icode_decode(bytes, limit?)`
- `ClickAnswer`: структура ответа, отправляемого фронтендом, содержит `seed` и массив координат `clicks`
- `encode_challenge(ch)`: преобразует `@captcha.Challenge` в `WireChallenge` и кодирует в байты
- `decode_click_answer(bytes)`: декодирует ответ клиента и возвращает `(seed, Array[@captcha.Click])`
