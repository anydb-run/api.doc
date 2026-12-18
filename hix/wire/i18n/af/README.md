# hix/wire

`hix` RPC-binêre lynprotokoldefinisie en nul-kopie-raamkodeer/ontkoderingsbibliotheek.

Definieer die lynformaat vir kliënt se massavrae `CallLi` (gekodeer met `icode`) en die bediener se stroomresponsrame `Frame`; bevat ingeboude kodeer/ontkoderingsfunksies vir ongetekende veranderlike-lengtehele getalle met LEB128, statusopsommingtoewysing en massabewerkingsgrensvalidasie.

Die tydstipbeplanningsimplementering is beskikbaar by [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Stel massavraavalidasiestrukture op en kodeer/ontkodeer responsrame:

```moonbit
// Stel 'n massaanroep met uitgebreide data op en valideer die grense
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

// Kodeer en loop stroomgewys deur die responsrame
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Koppelvlakbeskrywing

### Massavrae en uitbreidings

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Beskrywing van massaanroepe wat binne een HTTP-versoek oorgedra word; ondersteun `icode_encode()`, `icode_decode(bytes, limit?)` en `check(batch_limit?, max_arg_len?, max_body_len?)` vir parameter-geldigheidsvalidasie
- `CallExtra(ExtraKind, Bytes)`: Uitgebreide nutslaaie wat aan die hele massakraak gekoppel word; velde is `kind` en `data`
- `ExtraKind`: Opsomming van uitbreidingstipes; bied tans `CaptchaAnswer` en die `to_byte()`-omskakelingsmetode
- `EXTRA_CAPTCHA_ANSWER`: Bytekonstante vir die captcha-antwoord-uitbreidingstipe
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Versteklimiete vir massaanroepe per batch, maksimum parameterlengte en maksimum versoekliggaamgrootte

### Responsrame en toestandsmasjien

- `Frame(call_id, state, payload)`: Struktuur van 'n enkele RPC-responsraam; formaat is `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Kodeer na `Bytes` of skryf direk by `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Dekodeer 'n enkele raam vanaf die opgegewe verskuiwing of 'n nul-kopie-nutslaasny; gee die volgende raamverskuiwing terug
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Dekodeer alle responsrame of loop deur hulle met 'n raamgebaseerde terugroep (stop vroeër as die terugroep `false` teruggee)
- `State`: Raamtoestandopsomming; bevat `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` en `MiddlewareErr`; bied `to_byte()`, `from_byte(b)` en `is_terminal()`
- `FrameError`: Raamdekoderingsfouttipe; bevat `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` en `message()`
