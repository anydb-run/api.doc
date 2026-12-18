# hix/wire

Дефиниция на двоичния RPC протокол на линията и библиотека за кодиране/декодиране на кадри без копиране в `hix`.

Дефинира линейния формат на пакетните заявки от клиента `CallLi` (кодиране `icode`) и потоковите отговорни кадри от сървъра `Frame`. Вградени са кодиране/декодиране на беззнакови променливи по дължина числа LEB128, мапиране на перечисления на състояния и проверка на границите на пакетите.

Реализацията на планирането по време на изпълнение е описана в [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Пример за употреба

Включете в `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Създаване на пакетна заявка, проверка и кодиране/декодиране на отговорни кадри:

```moonbit
// Създаване на пакетно извикване с разширени данни и проверка на границите
let batch = @wire.CallLi(
  [1U],
  [7U],
  [b"\xaa\xbb"],
  extra_li=[@wire.CallExtra(CaptchaAnswer, b"ans")],
)
if batch.check() is None {
  let req_bytes = batch.icode_encode()
  let decoded_req = @wire.CallLi::icode_decode(req_bytes)
  ignore(decoded_req)
}

// Кодиране и потоково обхождане на отговорните кадри
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Описание на интерфейса

### Пакетни заявки и разширения

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Описание на пакетно извикване, пренасяно в една HTTP заявка. Поддържа проверка на валидността на параметрите чрез `icode_encode()`, `icode_decode(bytes, limit?)` и `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: Допълнителен полезен товар, прикрепен към цялата пакетна заявка. Полята са `kind` и `data`.
- `ExtraKind`: Перечисление на типовете разширения. Понастоящем предлага `CaptchaAnswer` и метода за преобразуване `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: Байтова константа за типа разширение с отговора на капча.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Стандартни граници за броя на извикванията в пакет, максималната дължина на един параметър и общия размер на тялото на заявката.

### Отговорни кадри и крайни автомати

- `Frame(call_id, state, payload)`: Структура на един отговорен RPC кадър. Форматът е `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: Кодиране в `Bytes` или директно добавяне в `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Декодиране на един кадър от зададен отмествач или нулево копиране на полезен товар. Връща отмествача до следващия кадър.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Декодиране на всички отговорни кадри или обхождане чрез обратен повик за всеки кадър (обратният повик прекратява обхождането, ако върне `false`).
- `State`: Перечисление на състоянията на кадрите, включващо `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`. Предлага `to_byte()`, `from_byte(b)` и `is_terminal()`.
- `FrameError`: Типове грешки при декодиране на кадри, включващи `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` и `message()`.
