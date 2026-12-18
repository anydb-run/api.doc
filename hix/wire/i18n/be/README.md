# hix/wire

`hix` — азначэнне бінарнага пратакола лініі RPC і бібліятэка кадыравання/дэкадыравання кадраў без капіравання.

Азначэнне лінейнага фармату пакетных запытаў кліента `CallLi` (кадзіраванне `icode`) і патокавых кадраў адказаў сервера `Frame`, з убудаваным кадыраваннем/дэкадыраваннем беззнаковых зменных даўжыні цэлых лікаў LEB128, адлюстраваннем пералічэнняў станаў і праверкай межаў пакетнай апрацоўкі.

Рэалізацыю часовага планавання гл. у [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Прыклад выкарыстання

Падключыце ў `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Стварыце праверку пакетнага запыту і кадыруйце/дэкадуйце кадры адказаў:

```moonbit
// Стварыце пакетны выклік з дадатковымі данымі і праверце межы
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

// Кадуйце і па патоку прайдзіцеся па кадрах адказаў
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Апісанне інтэрфейсаў

### Пакетныя запыты і пашырэнні

- `CallLi(id_li, func_li, arg_li, extra_li?)`: апісанне пакетнага выкліку, які перадаецца ў адным HTTP-запыце; падтрымлівае праверку карэктнасці параметраў з дапамогай `icode_encode()`, `icode_decode(bytes, limit?)` і `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: дадатковая нагрузка, якая далучаецца да ўсяго пакета запытаў; мае палі `kind` і `data`
- `ExtraKind`: пералічэнне тыпаў пашырэнняў; цяпер даступныя `CaptchaAnswer` і метад пераўтварэння `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: канстанта байта для тыпу пашырэння з адказам на капчу
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: дэфолтныя межы для колькасці выклікаў у пакете, даўжыні аднаго параметра і агульнага аб'ёму цела запыту

### Кадры адказаў і станавыя аўтаматы

- `Frame(call_id, state, payload)`: структура аднаго кадра RPC-адказу; фармат — `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: кадуе ў `Bytes` або непасрэдна дадае змест у `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: дэкадуе адзін кадр з указанай пазіцыі або стварае зрэз нагрузкі без капіравання; вяртае пазіцыю наступнага кадра
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: дэкадуе ўсе кадры адказаў або абыходзіць іх з выклікам функцыі для кожнага кадра (пры вяртанні `false` з функцыі абыход спыняецца)
- `State`: пералічэнне станаў кадра, якое ўключае `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; мае метады `to_byte()`, `from_byte(b)` і `is_terminal()`
- `FrameError`: тып памылак дэкадыравання кадраў; уключае `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` і `message()`
