# hix/captcha

Посередник для каптчі за кліками та інкапсуляція лінійного протоколу для RPC-сервера `hix`.

Після підключення посередника маршрутизації HTTP автоматично обробляється розсилка завдань за `POST /captcha`, а під час виклику `extract_captcha` у функції обробки RPC розкодовуються координати кліків користувача з розширеного навантаження пакетного запиту, викликається базова перевірка, а за невдачі чи відсутності даних автоматично розсилається нове завдання та кадр стану `Captcha`.

Базовий рушій частинкової каптчі див. у [captcha](https://github.com/anydb-run/api/tree/main/captcha), безстаневе зберігання насіння на основі Valkey/Redis див. у [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Приклад використання

Імпортуйте в `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Підключіть посередник каптчі та витягуйте й перевіряйте дані на захищених RPC-кінцевих точках:

```moonbit
// Ініціалізуйте базовий екземпляр каптчі та підключіть посередник (за замовчуванням слухає POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// У RPC-інтерфейсах, що потребують перевірки «людина проти бота», викличте витягувач
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Опис інтерфейсів

### Посередник і витягувач

- `DEFAULT_CAPTCHA_PATH`: шлях маршруту за замовчуванням для створення завдань — `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: максимальна дозволена кількість байтів для розширеного навантаження з відповіддю про кліки
- `CaptchaLayer(cap, path?)`: реалізує `@srv.Layer`, перехоплює `POST <path>`, повертає завдання з кодуванням `icode` та встановлює `Cache-Control: no-store`, одночасно ін'єктує бекенд перевірки у нижчестоящі RPC
- `Captcha()`: тип позначки успішного проходження каптчі
- `extract_captcha(ctx)`: розкодовує відповідь про кліки з `ctx.captcha_answer()` і перевіряє її (у межах одного пакета перевірка виконується лише раз); за відсутності або невдалої перевірки створює нове завдання й викидає `Status(Captcha, ...)` із кодованим навантаженням

### Допоміжні засоби лінійного протоколу та кодування

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: тип-обгортка для насіння каптчі фіксованої довжини — 16 байтів
- `WireKind` / `WireRound` / `WireChallenge`: структури лінійного протоколу завдань, узгоджені з `Captcha.hix` на фронтенді; підтримують `icode_encode()` та `icode_decode(bytes, limit?)`
- `ClickAnswer`: структура відповіді, надісланої фронтендом, що містить `seed` і масив координат `clicks`
- `encode_challenge(ch)`: перетворює `@captcha.Challenge` на `WireChallenge` і кодує в байти
- `decode_click_answer(bytes)`: розкодовує відповідь клієнта і повертає `(seed, Array[@captcha.Click])`
