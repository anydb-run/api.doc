# hix/wire

`hix` RPC ئىككىلىك سىزىق پروتوكولىنىڭ ئېنىقلىمى ۋە نۆل كۆچۈرۈش رامكىسى كودلاش-دېكودلاش كۇتۇپخانىسى.

خېرىدار تەرەپنىڭ توپلاملىق سورىشى `CallLi`（`icode` كودلاش） ۋە مۇلازىمەتچى تەرەپنىڭ ئېقىن شەكلىدىكى جاۋاب رامكىسى `Frame` نىڭ سىزىق فورماتىنى ئېنىقلايدۇ؛ ئىچكى قۇرۇلمىسىدا ئىمىزسىز ئۆزگىرىشچان ئۇزۇنلۇقلۇق پۈتۈن سان LEB128 نى كودلاش-دېكودلاش، ھالەت تۈر تىزىملىقىنى ماسلاشتۇرۇش ۋە توپلاملىق ئىشلىتىش چېگراسىنى تەكشۈرۈش مەۋجۇت.

ئىجرا ۋاقتىدىكى تەنظىملەش ئەمەلگە ئاشۇرۇلۇشىنى [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) دىن كۆرۈڭ.

## ئىشلىتىش مىسالى

`moon.pkg` غا كىرگۈزۈڭ:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

توپلاملىق سورىش قۇرۇپ، جاۋاب رامكىسىنى تەكشۈرۈپ كودلاش-دېكودلاڭ:

```moonbit
// كېڭەيتىلگەن سانلىق مەلۇمات ئۆز ئىچىگە ئالغان توپلاملىق چاقىرىقنى قۇرۇپ، چېگراسىنى تەكشۈرۈڭ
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

// كودلاپ، جاۋاب رامكىلىرىنى ئېقىن شەكلىدە ئايلىنىپ ئۆتۈڭ
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## ئارايۈز چۈشەندۈرۈشى

### توپلاملىق سورىش ۋە كېڭەيتىش

- `CallLi(id_li, func_li, arg_li, extra_li?)`: بىر قېتىملىق HTTP سورىشىدا يوللىنىدىغان توپلاملىق چاقىرىق تەسۋىرى؛ `icode_encode()`، `icode_decode(bytes, limit?)` ۋە `check(batch_limit?, max_arg_len?, max_body_len?)` ئارقىلىق پارامېتىرلارنىڭ قانۇنمۇۋىيلىقىنى تەكشۈرۈشنى قوللايدۇ
- `CallExtra(ExtraKind, Bytes)`: پۈتكۈل توپلاملىق سورىشقا قوشۇلغان كېڭەيتىلگەن يۈك؛ مەيدانلىرى `kind` ۋە `data`
- `ExtraKind`: كېڭەيتىش تۈرىنىڭ تۈر تىزىملىكى؛ ھازىر `CaptchaAnswer` ۋە `to_byte()` ئۆزگەرتىش ئۇسۇلى تەمىنلەنگەن
- `EXTRA_CAPTCHA_ANSWER`: كاپتچا جاۋابى كېڭەيتىش تۈرىنىڭ بايت تۇراقلىقى
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: تەكلىپلىك بىر توپلاملىق چاقىرىق كۆپىنچە چېكى، بىر پارامېتىر ئۇزۇنلۇق چېكى ۋە پۈتكۈل سورىش بەدىنىنىڭ ئەڭ چوڭ چېكى

### جاۋاب رامكىسى ۋە ھالەت ماشىنىسى

- `Frame(call_id, state, payload)`: بىر دانە RPC جاۋاب رامكىسىنىڭ قۇرۇلمىسى؛ فورماتى `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: كودلاپ `Bytes` قىلىدۇ ياكى بىۋاسىتە `@buf.ByteBuf` غا قوشۇپ يازىدۇ
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: بەلگىلەنگەن يۆتكىلىشتىن بىر رامكىنى دېكودلايدۇ ياكى نۆل كۆچۈرۈش يۈك قىسمىنى كەسكىنلەيدۇ؛ كېيىنكى رامكىنىڭ يۆتكىلىش ئورنىنى قايتۇرىدۇ
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: بارلىق جاۋاب رامكىلىرىنى دېكودلايدۇ ياكى رامكا بويىچە قايتا چاقىرىش ئارقىلىق ئايلىنىپ ئۆتىدۇ（قايتا چاقىرىش `false` قايتۇرسا ئالدىن توختايدۇ）
- `State`: رامكا ھالەتلىرىنىڭ تۈر تىزىملىكى؛ `Ok`، `StreamItem`، `StreamEnd`، `Err`، `Captcha`، `NeedSignin`، `NoPermission`، `RateLimit`، `Timeout`، `MissFunc`، `ArgsInvalid`، `BatchLimit`، `Internal` ۋە `MiddlewareErr` نى ئۆز ئىچىگە ئالىدۇ؛ `to_byte()`، `from_byte(b)` ۋە `is_terminal()` تەمىنلەيدۇ
- `FrameError`: رامكا دېكودلاش خاتالىقىنىڭ تۈرى؛ `Truncated`، `Overflow`، `NonMinimalVarint`، `BadState(Byte)` ۋە `message()` نى ئۆز ئىچىگە ئالىدۇ
