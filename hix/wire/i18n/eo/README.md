# hix/wire

`hix` Difino de la binara liniprotokolo por RPC kaj biblioteko por senkopia kodado/malkodado de kadroj.

Difinas la liniformaton por amasaj klientaj petoj `CallLi` (koditaj per `icode`) kaj por fluaj respondaj kadroj `Frame` ĉe la servilo; ĝi enkonstruas kodadon/malkodadon de senmarkaj vari-longaj entjeroj per LEB128, mapadon de stataj enumeracioj kaj kontrolon de amasaj limoj.

La realigo de tempiga dumfunkcia disponado troviĝas ĉe [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Ekzemplo de uzo

Enkonduku en `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Konstruu amasan peton, kontrolu ĝin kaj kodu/malkodu respondajn kadrojn:

```moonbit
// Konstruu amasan vokon kun kromaj datumoj kaj kontrolu la limojn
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

// Kodu kaj flu-travetu la respondajn kadrojn
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Priskribo de la interfaco

### Amasaj petoj kaj kromaj datumoj

- `CallLi(id_li, func_li, arg_li, extra_li?)`: priskribo de amasa voko portata en unu HTTP-peto; subtenas la kontrolon de parametroj `icode_encode()`, `icode_decode(bytes, limit?)` kaj `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: kroma ŝarĝo aldonita al la tuta amaso de petoj, kun la kampoj `kind` kaj `data`
- `ExtraKind`: enumeracio de kromaj tipoj; nuntempe disponigas `CaptchaAnswer` kaj la konvertan metodon `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: konstanta bajto por la kroma tipo de respondo al kontrolbildo
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: defaultaj limoj por voko en unu amaso, longo de unu parametro kaj tuta korpo de peto

### Respondaj kadroj kaj ŝtatumaj maŝinoj

- `Frame(call_id, state, payload)`: strukturo de unuopa RPC-responda kadro, en la formato `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodas la kadron al `Bytes` aŭ rekte aldonas ĝin al `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: malkodas unu kadron de donita ofseto aŭ malkodas senkopian tranĉaĵon de la ŝarĝo; revenigas la ofseton de la sekva kadro
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: malkodas ĉiujn respondajn kadrojn aŭ travertas ilin per kadro-post-kadro per funkcio de reveno (antaŭtempa ĉeso, se la funkcio de reveno redonas `false`)
- `State`: enumeracio de kadraj statoj, inkluzive de `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` kaj `MiddlewareErr`; disponigas `to_byte()`, `from_byte(b)` kaj `is_terminal()`
- `FrameError`: tipo de eraro dum malkodado de kadro, inkluzive de `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` kaj `message()`
