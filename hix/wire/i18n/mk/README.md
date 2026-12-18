# hix/wire

Дефиниција на двојниот жичен протокол за RPC и библиотека за кодирање/декодирање на фрејмови со нула-копирање.

Го дефинира жичниот формат за групни барања на клиентот `CallLi` (кодирање `icode`) и стримски одговорни фрејмови на серверот `Frame`; вклучува вградено LEB128 кодирање/декодирање на беззнаковни променливо-долги цели броеви, мапирање на енулации на состојби и проверка на граници на групни операции.

Реализацијата на рутинирањето во време на извршување — видете [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Пример за употреба

Внесете го во `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Конструирајте, проверете и кодирајте/декодирајте одговорни фрејмови за групни барања:

```moonbit
// Конструирајте групен повик со проширени податоци и проверете ги граничните вредности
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

// Кодирајте и прелистајте ги одговорните фрејмови по стрим
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Опис на интерфејсот

### Групни барања и проширувања

- `CallLi(id_li, func_li, arg_li, extra_li?)`: опис на групни повик што се носи во едно HTTP барање; поддржува проверка на валидноста на параметрите преку `icode_encode()`, `icode_decode(bytes, limit?)` и `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: проширено корисно товарно податче приложено кон целото групно барање; полињата се `kind` и `data`
- `ExtraKind`: енулација на типови проширувања; моментално нуди `CaptchaAnswer` и метод за конверзија `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: константа во бјтови за тип на проширување со одговор на капча
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: стандардни горни граници за број на повици по група, должина на еден параметар и вкупна големина на телото на барањето

### Одговорни фрејмови и автомат со состојби

- `Frame(call_id, state, payload)`: структура на поединечен RPC-одговорен фрејм; форматот е `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: кодирање во `Bytes` или директно дополнување во `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: декодирање на поединечен фрејм од зададено поместување или нула-копиран сечок од корисното товарно податче; враќа поместување на следниот фрејм
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: декодирање на сите одговорни фрејмови или прелиставање со повик-функција по фрејм (прекинува кога повиканата функција враќа `false`)
- `State`: енулација на состојби на фрејмот; опфаќа `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; нуди `to_byte()`, `from_byte(b)` и `is_terminal()`
- `FrameError`: тип на грешка при декодирање на фрејм; опфаќа `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` и `message()`
