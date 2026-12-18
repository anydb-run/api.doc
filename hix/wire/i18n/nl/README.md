# hix/wire

`hix` Definitie van het binaire RPC-lijnprotocol en een zero-copy frame-encodering/-decoderingsbibliotheek.

Definieert het lijnformaat voor batchaanvragen van de client `CallLi` (gecodeerd met `icode`) en gestreamde responsframes van de server `Frame`. Bevat ingebouwde LEB128-encodering/-decodering voor unsigned variabelenlengte-integers, mapping van status-enum's en validatie van batchgrenzen.

Zie [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) voor de runtime-scheduling-implementation.

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construeer batchaanvragen, valideer en encodeer/decodeer responsframes:

```moonbit
// Construeer een batchaanroep met extensiegegevens en valideer de grenzen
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

// Encodeer en itereer gestreamde responsframes
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Interfacebeschrijving

### Batchaanvragen en extensies

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Beschrijving van een batchaanroep die binnen één HTTP-verzoek wordt verzonden. Ondersteunt parametervalidatie met `icode_encode()`, `icode_decode(bytes, limit?)` en `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Extra payload die aan de gehele batchaanvraag wordt toegevoegd, met de velden `kind` en `data`
- `ExtraKind`: Enum voor extensietypen, momenteel met `CaptchaAnswer` en de conversiemethode `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: Byteconstante voor het extensietype met het captcha-antwoord
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Standaardlimieten voor het aantal aanroepen per batch, de maximale lengte van een enkele parameter en de totale grootte van de requestbody

### Responsframes en toestandsmachine

- `Frame(call_id, state, payload)`: Structuur van een enkel RPC-responsframe, in het formaat `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Encodeert naar `Bytes` of schrijft direct append naar `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Decodeert een enkel frame vanaf een opgegeven offset of een zero-copy payload-slice, en geeft de offset van het volgende frame terug
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Decodeert alle responsframes of itereert frame voor frame met een callback (vroegtijdige beëindiging als de callback `false` retourneert)
- `State`: Enum voor frametoestanden, met `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` en `MiddlewareErr`. Biedt `to_byte()`, `from_byte(b)` en `is_terminal()`
- `FrameError`: Type voor frame-decodeerfouten, met `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` en `message()`
