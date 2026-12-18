# hix/wire

`hix` — муайянкунии протоколи хаттии байтии RPC ва китобхонаи рамзгузорӣ/рамзкушоии фреймҳо бо нул-кӯчонӣ.

Шакли хаттиро барои дархостҳои дастагии муштарӣ `CallLi` (бо рамзгузории `icode`) ва фреймҳои ҷавоби ҷараёнии серверӣ `Frame` муайян мекунад; рамзгузорӣ/рамзкушоии дохилии ададҳои бе нишон бо дарозии тағйирёбанда LEB128, харитаи перечислениҳои ҳолат ва санҷиши ҳудудҳои коркарди дастагӣ дорад.

Татбиқи ҷадвали вақти иҷро дар [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) нишон дода шудааст.

## Мисоли истифода

Дар `moon.pkg` ворид кунед:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Дархости дастагиро сохта, санҷишро анҷом диҳед ва фреймҳои ҷавобро рамзгузорӣ/рамзкушоӣ кунед:

```moonbit
// Сохтани даъвати дастагӣ бо додаҳои иловагӣ ва санҷиши ҳудудҳо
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

// Рамзгузорӣ ва гузариши ҷараёнии фреймҳои ҷавоб
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Шарҳи интерфейсҳо

### Дархостҳои дастагӣ ва иловаҳо

- `CallLi(id_li, func_li, arg_li, extra_li?)`: тавсифи даъватҳои дастагие, ки дар як дархости HTTP интиқол дода мешаванд; санҷиши қонунияти параметрҳо бо `icode_encode()`, `icode_decode(bytes, limit?)` ва `check(batch_limit?, max_arg_len?, max_body_len?)`-ро дастгирӣ мекунад
- `CallExtra(ExtraKind, Bytes)`: бори иловагие, ки ба тамоми дастаи дархостҳо пайваст карда мешавад; майдонҳои он `kind` ва `data` мебошанд
- `ExtraKind`: перечислени навъҳои иловаҳо; айни замон `CaptchaAnswer` ва усули табдилдиҳии `to_byte()`-ро пешниҳод мекунад
- `EXTRA_CAPTCHA_ANSWER`: константи байтии навъи иловаи ҷавоб ба каптча
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: ҳадди муқаррарии даъватҳо дар як даста, ҳадди максималии дарозии як параметр ва ҳадди максималии ҳаҷми бадани дархост

### Фреймҳои ҷавоб ва автомати ҳолатӣ

- `Frame(call_id, state, payload)`: сохтори як фрейми ҷавоби RPC; шакли он `varint(call_id) | state(1B) | varint(len) | payload` аст
- `Frame::encode()` / `Frame::encode_into(buf)`: рамзгузорӣ ба `Bytes` ё иловаи мустақими нависандагӣ ба `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: аз ҷойи муайян як фреймро рамзкушоӣ кардан ё буриши нул-кӯчонии борро гирифтан; ҷойи фрейми навбатиро бармегардонад
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: ҳамаи фреймҳои ҷавобро рамзкушоӣ кардан ё онҳоро бо якборагузаронии ҳар фрейм мегардан (агар callback `false` баргардонад, раванд пеш аз муҳлат қатъ мешавад)
- `State`: перечислени ҳолатҳои фрейм, ки `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` ва `MiddlewareErr`-ро дар бар мегирад; усулҳои `to_byte()`, `from_byte(b)` ва `is_terminal()`-ро пешниҳод мекунад
- `FrameError`: навъи хатоҳои рамзкушоии фрейм, ки `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` ва `message()`-ро дар бар мегирад
