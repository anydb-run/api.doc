# hix/wire

Дефиниција бинарног RPC протокола и библиотека за кодирање/декодирање оквира без копирања података у `hix`.

Дефинише формат протокола за групне захтеве клијента `CallLi` (кодоване помоћу `icode`) и оквире за стриминг одговора сервера `Frame`, уз уграђено кодирање/декодирање беззнакових променљиво-дужинских целих бројева LEB128, мапирање енумерација стања и проверу граница групне обраде.

Реализацију рутирања у време извршавања погледајте у [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Пример употребе

Уведене у `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Конструисање групног захтева, провера и кодирање/декодирање оквира одговора:

```moonbit
// Конструисање групног позива са проширеним подацима и провера граница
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

// Кодирање и стриминг-прелазак оквира одговора
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Опис интерфејса

### Групни захтеви и проширења

- `CallLi(id_li, func_li, arg_li, extra_li?)`: опис групног позива који се шаље у једном HTTP захтеву; подржава проверу исправности параметара кроз `icode_encode()`, `icode_decode(bytes, limit?)` и `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: додатно оптерећење приложено целом групном захтеву; поља су `kind` и `data`
- `ExtraKind`: енумерација типова проширења; тренутно обухвата `CaptchaAnswer` и метод за конверзију `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: бајтовска константа типа проширења за одговор на капчу
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: подразумевани максимални број позива по групи, максимална дужина једног параметра и укупна максимална величина тела захтева

### Оквири одговора и стањни аутомат

- `Frame(call_id, state, payload)`: структура једног RPC оквира одговора, формата `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: кодира у `Bytes` или директно дописује у `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: декодира један оквир са задатог помераја или пресеца оптерећење без копирања; враћа померај следећег оквира
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: декодира све оквире одговора или их прелази функцијом повратног позива по оквир (прекин ако функција врати `false`)
- `State`: енумерација стања оквира, обухвата `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; пружа `to_byte()`, `from_byte(b)` и `is_terminal()`
- `FrameError`: тип грешке при декодирању оквира, обухвата `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` и `message()`
