# hix/wire

Определение бинарного сетевого протокола RPC для `hix` и библиотека кодирования/декодирования кадров без копирования данных.

Определяет сетевой формат пакетных запросов клиента `CallLi` (кодирование `icode`) и кадров потоковых ответов сервера `Frame`. Включает встроенные кодирование/декодирование беззнаковых целых переменной длины по LEB128, сопоставление перечислений состояний и проверку границ пакетной обработки.

Реализация планирования во время выполнения описана в [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Пример использования

Подключите в `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Создайте пакетный запрос, выполните проверку и декодируйте кадры ответов:

```moonbit
// Создайте пакетный вызов с дополнительными данными и проверьте границы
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

// Кодирование и потоковый обход кадров ответов
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Описание интерфейсов

### Пакетные запросы и расширения

- `CallLi(id_li, func_li, arg_li, extra_li?)`: описание пакетного вызова, передаваемого в одном HTTP-запросе. Поддерживает проверку корректности параметров с помощью `icode_encode()`, `icode_decode(bytes, limit?)` и `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: дополнительные данные, привязанные ко всему пакету запросов. Содержит поля `kind` и `data`
- `ExtraKind`: перечисление типов расширений. На данный момент включает `CaptchaAnswer` и метод преобразования `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: байтовая константа типа расширения с ответом на капчу
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: значения по умолчанию для максимального количества вызовов в пакете, максимальной длины аргумента и максимального размера тела запроса

### Кадры ответов и конечный автомат

- `Frame(call_id, state, payload)`: структура кадра RPC-ответа. Формат: `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: кодирование в `Bytes` или прямая дозапись в `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: декодирование одного кадра с указанного смещения или создание среза полезной нагрузки без копирования. Возвращает смещение до следующего кадра
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: декодирование всех кадров ответов или обход с обратным вызовом для каждого кадра (обратный вызов, возвращающий `false`, прерывает обход)
- `State`: перечисление состояний кадров, включающее `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`. Содержит методы `to_byte()`, `from_byte(b)` и `is_terminal()`
- `FrameError`: тип ошибок декодирования кадров. Включает `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` и метод `message()`
