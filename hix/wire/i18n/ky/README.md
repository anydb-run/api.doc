# hix/wire

`hix` RPC бинардык линия протоколу аныктамасы жана нөл көчүрүүчү кадр коддоо-чечүү китепканасы.

Кардардын топтомдук сурам `CallLi` (`icode` коддоо) жана сервердин агымдык жооп кадрлары `Frame` үчүн линия форматы аныкталат; ичинде белгисиз өзгөрмө узундуктагы LEB128 коддоо-чечүү, абал энумерациясы карталоо жана топтом чектерин текшерүү бар.

Иштөө убактысындагы жөндөө ишке ашырылышы [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) бөлүмүндө көрсөтүлгөн.

## Колдонуу мисалы

`moon.pkg` файлына киргизиңиз:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Топтомдук сурамды түзүп, текшерүү жана жооп кадрларын коддоо-чечүү:

```moonbit
// Кеңейтилген маалымат камтылган топтомдук чакырууну түзүп, чектерин текшериңиз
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

// Коддоп, жооп кадрларын агымдык түрдө кайтарып чыгыңыз
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Интерфейстердин түшүндүрмөсү

### Топтомдук сурамдар жана кеңейтмелер

- `CallLi(id_li, func_li, arg_li, extra_li?)`: бир HTTP сурамы менен жөнөтүлүүчү топтомдук чакыруу сүрөттөмөсү; `icode_encode()`, `icode_decode(bytes, limit?)` жана `check(batch_limit?, max_arg_len?, max_body_len?)` параметрлеринин мыйзамдуулугун текшерүүнү колдойт
- `CallExtra(ExtraKind, Bytes)`: бүт топтомдук сурамга кошулган кеңейтмелүү жүк; талаалары — `kind` жана `data`
- `ExtraKind`: кеңейтме түрлөрүнүн энумерациясы; учурда `CaptchaAnswer` жана `to_byte()` өзгөртүү ыкмасы сунушталат
- `EXTRA_CAPTCHA_ANSWER`: капча жообунун кеңейтме түрүн билдирген байт туруктуусу
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: бир топтомдун максималдуу чакыруу саны, бир параметрдин максималдуу узундугу жана жалпы сурам денесинин максималдуу узундугу

### Жооп кадрлары жана абал машинасы

- `Frame(call_id, state, payload)`: бир RPC жооп кадрларынын түзүлүшү; форматы — `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: `Bytes` форматына коддоо же `@buf.ByteBuf` буферине түздөн-түз кошуп жазуу
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: белгиленген жылыштан бир кадрды же нөл көчүрүүчү жүк ордун чечүү; кийинки кадрдын жылышын кайтарат
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: бардык жооп кадрларын чечүү же кадр сайын колбек аркылуу кайтарып чыгуу (колбек `false` кайтарса, эрте токтотулат)
- `State`: кадр абалы энумерациясы; `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr` камтылат; `to_byte()`, `from_byte(b)` жана `is_terminal()` ыкмалары бар
- `FrameError`: кадр чечүү катасынын түрү; `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` жана `message()` камтыйт
