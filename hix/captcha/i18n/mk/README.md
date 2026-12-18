# hix/captcha

Средински слој за капча со кликнување и обвивка за жичен протокол наменет за `hix` RPC-сервер.

По монтирањето на HTTP-рутирачкиот средински слој, автоматски се обработува испраќањето на прашања преку `POST /captcha`, а кога RPC-функцијата за обработка ја повика `extract_captcha`, од проширениот корисен товар на групното барање се декодираат координатите на кликнувањето на корисникот, се повикува основната проверка и во случај на неуспех или недостиг автоматски се испраќа ново прашање заедно со `Captcha` статусен фрејм.

Основниот мотор за капча со честички погледнете на [captcha](https://github.com/anydb-run/api/tree/main/captcha), а бездржавното складирање на семки базирано на Valkey/Redis погледнете на [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Пример за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Монтирајте го капча-срединскиот слој и извлечете ја проверката на заштитените RPC-крајни точки:

```moonbit
// Иницијализирајте го основниот примерок на капча и монтирајте го срединскиот слој (по подразбирање слуша на POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Во RPC-интерфејсот што бара проверка човек-машина, повикајте го извлекувачот
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Опис на интерфејсот

### Средински слој и извлекувач

- `DEFAULT_CAPTCHA_PATH`: стандардната патека за генерирање предизвик `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: максималниот дозволен број бајти за проширениот корисен товар на одговорот од кликнувањето
- `CaptchaLayer(cap, path?)`: го имплементира `@srv.Layer`, го пресретнува `POST <path>`, враќа предизвик кодиран со `icode` и поставува `Cache-Control: no-store`, а истовремено му вбризгува бекенд за проверка на долниот RPC-слој
- `Captcha()`: тип што означува успешна проверка на капча
- `extract_captcha(ctx)`: го декодира одговорот од кликнувањето од `ctx.captcha_answer()` и го проверува (се проверува само еднаш во истата партија); при недостиг или неуспех на проверката генерира нов предизвик и исфрла `Status(Captcha, ...)` со кодиран корисен товар

### Жичен протокол и кодирачки помагања

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: обвивачки тип за семка на капча со фиксна должина од 16 бајти
- `WireKind` / `WireRound` / `WireChallenge`: структури на жичен протокол за предизвик усогласени со фронтендскиот `Captcha.hix`, со поддршка за `icode_encode()` и `icode_decode(bytes, limit?)`
- `ClickAnswer`: структура на одговорот испратен од фронтендот, што ги содржи `seed` и низата координати `clicks`
- `encode_challenge(ch)`: го претвора `@captcha.Challenge` во `WireChallenge` и го кодира во бајти
- `decode_click_answer(bytes)`: го декодира одговорот од клиентот и враќа `(seed, Array[@captcha.Click])`
