# hix/wire

`hix` RPC binaarse liiniprotokollide määratlus ja nullkopeerimisega raamide kodeerimis-dekodeerimisraamatukogu.

Määratleb kliendi partii-päringute `CallLi` (`icode` kodeering) ja serveri voogvastuste raamide `Frame` liiniformaadid; sisaldab märgita muutuvpikkusega täisarvude LEB128 kodeerimist ja dekodeerimist, olekuenumite kaardistamist ning partii piiride kontrolli.

Käitusaja ajastuse teostus asub aadressil [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Kasutusnäide

Impordi failis `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Loo partii-päringu kontroll ning kodeeri/dekodeeri vastusraamid:

```moonbit
// Loo laiendatud andmetega partii-kõne ja kontrolli piire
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

// Kodeeri ning läbita vastusraamid vooguna
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Liidese kirjeldus

### Partii-päringud ja laiendused

- `CallLi(id_li, func_li, arg_li, extra_li?)`: ühe HTTP-päringuga edastatav partii-kõnede kirjeldus; toetab parameetrite õigsuse kontrolli funktsioonidega `icode_encode()`, `icode_decode(bytes, limit?)` ja `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: kogu partii-päringule lisatav laiendatud kandmeosa, väljad `kind` ja `data`
- `ExtraKind`: laiendustüüpide enum, praegu pakub `CaptchaAnswer` ja `to_byte()` teisendusmeetodit
- `EXTRA_CAPTCHA_ANSWER`: captcha-vastuse laiendustüübi baitkonstant
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: vaikimisi partii-kõnede ülempiir, ühe parameetri pikkuse ülempiir ja päringu keha ülempiir

### Vastusraamid ja olekumasin

- `Frame(call_id, state, payload)`: ühe RPC-vastusraami struktuur, vorming on `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: kodeerib andmed `Bytes`-iks või lisab need otse objektile `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: dekodeerib määratud nihkest alates ühe raami või nullkopeerimisega kandmeosa lõike, tagastab järgmise raami nihkepositsiooni
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: dekodeerib kõik vastusraamid või läbib need raami kaupa tagasiside abil (tagasiside `false` tagastamisel lõpetatakse ennetähtaegselt)
- `State`: raami oleku enum, hõlmab `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`; pakub meetodeid `to_byte()`, `from_byte(b)` ja `is_terminal()`
- `FrameError`: raami dekodeerimise veatüüp, hõlmab `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` ja `message()`
