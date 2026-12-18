# hix/wire

`hix` mìneachadh pròtacal loidhne binary RPC agus leabharlann còdachaidh/dhì-chòdachaidh fhrèaman gun leth-bhreac.

Mìneachadh cruth loidhne airson iarrtasan buidhne an neach-dèiligidh `CallLi` (`icode` còdachadh) agus fhrèaman freagairt srutha an fhrithealaiche `Frame`, le còdachadh/dhì-chòdachadh LEB128 airson slàn-àireamhan gun chomharra le fad ioma-ghnèitheach, mapadh eunamadan staid, agus dearbhadh crìochan buidhne togte a-staigh.

Chithear cur an gnìomh aireachaidh aig àm ruith ann an [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Eisimpleir cleachdaidh

Thoir a-steach ann an `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Cruthaich, dearbhaich iarrtasan buidhne, agus còdaich/dhì-chòdaich fhrèaman freagairt:

```moonbit
// Cruthaich gairm bhuidhne le dàta leudachaidh agus dearbhaich na crìochan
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

// Còdaich agus siubhail tro fhrèaman freagairt mar shruth
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Mìneachadh nan eadar-aghaidhean

### Iarrtasan buidhne agus leudachaidhean

- `CallLi(id_li, func_li, arg_li, extra_li?)`: tuairisgeul air gairmean buidhne a thèid a ghiùlan ann an aon iarrtas HTTP; tha e a' toirt taic do `icode_encode()`, `icode_decode(bytes, limit?)` agus dearbhadh dligheachd nam paramadairean le `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: luchd-bhreac leudachaidh a chuirear ri iarrtas buidhne gu lèir; 's iad `kind` agus `data` na raointean aige
- `ExtraKind`: eunamad seòrsaichean leudachaidh; tha `CaptchaAnswer` agus modh tionndaidh `to_byte()` rim faighinn an-dràsta
- `EXTRA_CAPTCHA_ANSWER`: cunbhalach bhait airson seòrsa leudachaidh freagairt captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: crìochan bunaiteach airson gairmean ann am buidheann, fad aon pharamadair, agus iomlan-chorp an iarrtais

### Fhrèaman freagairt agus inneal-staid

- `Frame(call_id, state, payload)`: structar airson aon fhrèam freagairt RPC; 's e a' chumadh aige `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: còdaich gu `Bytes` no sgrìobh gu dìreach a-steach do `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dì-chòdaich aon fhrèam bho shuidheachadh sònraichte no sgoltadh luchd-bhreac gun leth-bhreac; tilleadh suidheachadh an ath fhrèam
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dì-chòdaich a h-uile frèam freagairt no siubhail troimhe le gairm-fhillte airson gach frèam (stadaich tràth ma thilleas an gairm-fhillte `false`)
- `State`: eunamad staid fhrèam, a' gabhail a-steach `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; tha `to_byte()`, `from_byte(b)` agus `is_terminal()` rim faighinn
- `FrameError`: seòrsaichean mearachd dì-chòdachaidh fhrèam, a' gabhail a-steach `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` agus `message()`
