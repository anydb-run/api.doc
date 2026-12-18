# hix/wire

`hix` — визначення двійкового протоколу RPC та бібліотека кодування/декодування кадрів із нульовим копіюванням.

Визначає формат лінії для пакетних запитів клієнта `CallLi` (кодування `icode`) та кадрів потокової відповіді сервера `Frame`; вбудовано кодування/декодування беззнакових змінних цілих чисел LEB128, відображення переліку станів і перевірку меж пакетної обробки.

Реалізацію планування під час виконання див. у [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Приклад використання

Імпортуйте в `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Створення пакетного запиту, перевірка та кодування/декодування кадрів відповіді:

```moonbit
// Створіть пакетний виклик із розширеними даними та перевірте межі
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

// Кодуйте та потоково перебирайте кадри відповіді
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Опис інтерфейсу

### Пакетні запити та розширення

- `CallLi(id_li, func_li, arg_li, extra_li?)`: опис пакетного виклику, що передається в одному HTTP-запиті; підтримує перевірку коректності параметрів за допомогою `icode_encode()`, `icode_decode(bytes, limit?)` та `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: додаткове корисне навантаження, прикріплене до всього пакету запитів; поля — `kind` і `data`
- `ExtraKind`: перелік типів розширень; наразі доступні `CaptchaAnswer` і метод перетворення `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: константа байта для типу розширення з відповіддю на капчу
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: стандартні обмеження кількості викликів у пакеті, максимальної довжини одного параметра та загального розміру тіла запиту

### Кадри відповіді та машина станів

- `Frame(call_id, state, payload)`: структура одного кадру відповіді RPC; формат — `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: кодування в `Bytes` або безпосереднє додавання даних у `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: декодування одного кадру зі зсуву або зрізу корисного навантаження без копіювання; повертає позицію наступного кадру
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: декодування всіх кадрів відповіді або пофреймове перебирання з колбеком (завершення, якщо колбек повертає `false`)
- `State`: перелік станів кадрів, що містить `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; надає методи `to_byte()`, `from_byte(b)` та `is_terminal()`
- `FrameError`: тип помилок декодування кадрів; охоплює `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` і метод `message()`
