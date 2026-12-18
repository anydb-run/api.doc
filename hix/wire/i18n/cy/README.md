# hix/wire

`hix` Diffiniad protocol llinell binwriaeth RPC a llyfrgell codi/dadcod fframiau heb gopiïo.

Diffinnir fformat llinell cais grŵp y cleient `CallLi` (codiad `icode`) a fframiau ymateb llifol y gweinydd `Frame`, gyda chodi/dadcod LEB128 cyfanrhifau di-arwydd hyd newidus, mapio rhaglenni cyflwr a gwirio ffiniau prosesu grŵp mewnol.

Gweld gweithredu gwasanaeth amser-ranediad yn [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Enghreifftiau o ddefnydd

Mewnosod yn `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Adeiladu cais grŵp, gwireddio ac codi/dadcod fframiau ymateb:

```moonbit
// Adeiladu alwad grŵp sy'n cynnwys data estynedig a gwireddio ffiniau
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

// Codio a throsglwyddo fframiau ymateb mewn llif
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Disgrifiad rhyngwyneb

### Caiau grŵp a chyd-destunau

- `CallLi(id_li, func_li, arg_li, extra_li?)`: disgrifiad alwadau grŵp a gludir mewn cais HTTP unigol, gyda chefnogaeth wirio dilysrwydd ar gyfer `icode_encode()`, `icode_decode(bytes, limit?)` a `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: llwyth estynedig a ychwanegir at y cais grŵp cyfan, gyda'r meysydd `kind` a `data`
- `ExtraKind`: rhagleni mathau estynedig, sy'n darparu `CaptchaAnswer` a'r dull `to_byte()` ar hyn o bryd
- `EXTRA_CAPTCHA_ANSWER`: cysonyn bythyn ar gyfer math estynedig ateb captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: terfynau rhagosodiadol ar gyfer nifer uchaf alwadau mewn un grŵp, hyd uchaf un paramedr a hyd uchaf cyfanswm corff y cais

### Fframiau ymateb a pheiriant cyflwr

- `Frame(call_id, state, payload)`: strwythur ffram ymateb RPC unigol, yn y fformat `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: codi i `Bytes` neu ychwanegu'n uniongyrchol at `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dadcodi ffram unigol o'r gwlith penodol neu darganfod llwyth heb gopiïo, gan ddychwelyn lleoliad gwlith y ffram nesaf
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dadcodi pob ffram ymateb neu drin ffram-wrth-ffram drwy galw cefn (terfynu'n barhau pan ddychwela'r cefn `false`)
- `State`: rhagleni cyflwr ffram, gan gynnwys `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`, gyda'r dulliau `to_byte()`, `from_byte(b)` a `is_terminal()`
- `FrameError`: mathau gwall dadcodi ffram, gan gynnwys `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` a `message()`
