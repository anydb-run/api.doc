# hix/wire

Sainmhíniú prótacail binnéaracha líne RPC `hix` agus leabharlann chódaithe/díchódaithe frámaí gan chóipeáil.

Sainmhínítear formáid líne iarratas comhpháirteacha ón gcliant `CallLi` (códaithe le `icode`) agus frámaí freagartha sruthaithe ón bhfreastalaí `Frame`. Tá códú/díchódú LEB128 do shlánuimhreacha gan chomhartha le fad athraitheach, mapáil eintéas stádais agus deimhniú teorainneacha comhpháirtíochta ionsuite.

Féach [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) le haghaidh cur i bhfeidhm an sceidealaithe ag an am rite.

## Samplaí úsáide

Tabhair isteach i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Cruthaigh deimhniú iarratais chomhpháirteach agus déan frámaí freagartha a chódú/díchódú:

```moonbit
// Cruthaigh glao comhpháirteach lena n-áirítear sonraí breise agus déan deimhniú ar na teorainneacha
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

// Códú agus dul thar na frámaí freagartha i sruth
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Míniú ar an gcomhéadan

### Iarratais chomhpháirteacha agus leathnúcháin

- `CallLi(id_li, func_li, arg_li, extra_li?)`: cur síos ar ghlao comhpháirteach a iompraítear in iarratas HTTP amháin; tacaíonn sé le `icode_encode()`, `icode_decode(bytes, limit?)` agus deimhniú dlisteanachas paraiméadair `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: lucht breise a chuirear leis an iarratas comhpháirteach ar fad; is iad `kind` agus `data` na réimsí
- `ExtraKind`: eintéas cineál leathnúcháin; soláthraítear `CaptchaAnswer` agus an modh tiontaithe `to_byte()` faoi láthair
- `EXTRA_CAPTCHA_ANSWER`: tairiseach baitéad do chineál leathnúcháin fhreagra captcha
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: teorainn réamhshocraithe do ghlao comhpháirteach amháin, teorainn réamhshocraithe do fhad aon pharaiméadair agus teorainn réamhshocraithe do mhéid iomlán choirp an iarratais

### Frámaí freagartha agus meaisín stádais

- `Frame(call_id, state, payload)`: struchtúr fráma freagartha RPC aonair; is é an fhoirm `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: códú go `Bytes` nó scríobh go díreach isteach i `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: díchódú fráma aonair nó sleamhnán lucht gan chóipeáil ón suíomh áirithe; an suíomh don chéad fráma eile a thabhairt ar ais
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: díchódú na bhfrámaí freagartha go léir nó dul tríd iad le glao ar ais in aghaidh gach fráma (stopann luath nuair a thugann an glao ar ais `false`)
- `State`: eintéas stádais fráma, lena n-áirítear `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; soláthraíonn sé `to_byte()`, `from_byte(b)` agus `is_terminal()`
- `FrameError`: cineál earráide díchódaithe fráma, lena n-áirítear `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` agus `message()`
