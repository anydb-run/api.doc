# hix/wire

`hix` — depinisyon ng binary-line protocol para sa RPC at library para sa zero-copy frame encoding/decoding.

Nagdepinisyon ng line format para sa `CallLi` (naka-encode gamit ang `icode`), ang maramihang request ng client, at sa `Frame`, ang streaming response frame ng server. May kasamang built-in na encoding/decoding para sa unsigned variable-length integer na LEB128, state enum mapping, at batch-boundary validation.

Ang implementasyon ng runtime scheduling ay makikita sa [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Halimbawa ng paggamit

I-import sa `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Buuin ang batch request, i-validate, at i-encode/decode ang mga response frame:

```moonbit
// Buuin ang batch call na may extended data at i-validate ang mga boundary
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

// I-encode at i-iterate nang streaming ang mga response frame
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Mga paliwanag sa interface

### Maramihang request at extension

- `CallLi(id_li, func_li, arg_li, extra_li?)`: deskripsyon ng batch call na dala ng isang HTTP request. Sinusuportahan nito ang `icode_encode()`, `icode_decode(bytes, limit?)`, at `check(batch_limit?, max_arg_len?, max_body_len?)` para sa pag-validate ng mga parameter
- `CallExtra(ExtraKind, Bytes)`: extension payload na idadaragdag sa buong batch ng request. Ang mga field nito ay `kind` at `data`
- `ExtraKind`: enum para sa mga uri ng extension. Kasalukuyang mayroong `CaptchaAnswer` at method na `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: byte constant para sa uri ng extension na sagot sa CAPTCHA
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: default na limitasyon para sa isang batch call, limitasyon sa haba ng bawat parameter, at kabuuang limitasyon sa request body

### Mga response frame at state machine

- `Frame(call_id, state, payload)`: istruktura ng isang RPC response frame. Ang format nito ay `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: i-encode bilang `Bytes` o direktang isulat sa `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: mag-decode ng isang frame mula sa isang partikular na offset, o mag-decode ng zero-copy payload slice. Ibabalik ang offset para sa susunod na frame
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: i-decode ang lahat ng response frame o i-iterate ang mga ito gamit ang isang callback (matitigil nang maaga kung magbabalik ang callback ng `false`)
- `State`: enum para sa mga estado ng frame, kabilang ang `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, at `MiddlewareErr`. Mayroon itong `to_byte()`, `from_byte(b)`, at `is_terminal()`
- `FrameError`: uri ng error sa pag-decode ng frame. Kasama rito ang `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)`, at `message()`
