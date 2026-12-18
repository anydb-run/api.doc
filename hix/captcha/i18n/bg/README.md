# hix/captcha

Среден софтуер за капча с избор и опаковане на протокола за линиите за RPC сървъра `hix`.

След монтиране на HTTP маршрутизиращия среден софтуер автоматично се обработва изпращането на задачи по `POST /captcha`, а при извикване на `extract_captcha` в RPC обработчика се декодират координатите на потребителските кликвания от разширения полезен товар на пакетните заявки, извиква се долното ниво за проверка и при неуспех или липса автоматично се изпращат нова задача и кадър със състояние `Captcha`.

Долното ниво на енгина за капча с частици е описано в [captcha](https://github.com/anydb-run/api/tree/main/captcha), а безсъстоятелното съхранение на семена чрез Valkey/Redis — в [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Пример за използване

Внесете в `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Монтирайте средния софтуер за капча и извличайте проверката в защитения RPC крайник:

```moonbit
// Инициализирайте екземпляр на долното ниво на капча и монтирайте средния софтуер (по подразбиране слуша POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Вътрешно в RPC интерфейса, изискващ проверка човек-машина, извикайте извличача
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Описание на интерфейсите

### Среден софтуер и извличач

- `DEFAULT_CAPTCHA_PATH`: стандартният маршрут за генериране на предизвикателство `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: максималният допустим брой байтове за разширения полезен товар с отговора на кликванията
- `CaptchaLayer(cap, path?)`: реализира `@srv.Layer`, прехваща `POST <path>`, връща предизвикателство, кодирано с `icode`, и задава `Cache-Control: no-store`, като същевременно инжектира бекенда за проверка в последващите RPC слоеве
- `Captcha()`: тип за маркер на успешна проверка на капча
- `extract_captcha(ctx)`: декодира отговора на кликванията от `ctx.captcha_answer()` и го проверява (проверява се само веднъж за пакет); при липса или неуспешна проверка генерира ново предизвикателство и изхвърля `Status(Captcha, ...)` с кодиран полезен товар

### Допълнителни средства за протокола на линиите и кодирането

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: тип за опаковане на семена за капча с фиксирана дължина от 16 байта
- `WireKind` / `WireRound` / `WireChallenge`: структури на протокола на линиите за предизвикателства, съответстващи на `Captcha.hix` на фронтенда, с поддръжка на `icode_encode()` и `icode_decode(bytes, limit?)`
- `ClickAnswer`: структура на отговора, изпратен от фронтенда, съдържаща `seed` и масив от координати `clicks`
- `encode_challenge(ch)`: преобразува `@captcha.Challenge` в `WireChallenge` и го кодира като байтове
- `decode_click_answer(bytes)`: декодира отговора на клиента и връща `(seed, Array[@captcha.Click])`
