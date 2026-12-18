# hix/wire

`hix` – definition af binær RPC-lineprotocol samt bibliotek til zero-copy kodning/afkodning af frames.

Definerer linjeformatet for klientens batchforespørgsler `CallLi` (`icode`-kodet) og serverens strømningsbaserede responsframes `Frame`. Indbygget ulignede variable-heltals LEB128-kodning/afkodning, statusenum-mapping samt batchgrænsevalidering.

Implementeringen af runtime-schedulering findes i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Brugseksempel

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Konstruer batchforespørgsler, valider dem og kod/afkod responsframes:

```moonbit
// Konstruer et batchkald med udvidelsesdata og valider grænser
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

// Kod og iterér strømningsvist over responsframes
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Interfacebeskrivelse

### Batchforespørgsler og udvidelser

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Beskrivelse af batchkald, der transporteres i en enkelt HTTP-forespørgsel. Understøtter validering af parametres gyldighed via `icode_encode()`, `icode_decode(bytes, limit?)` og `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: Udvidelsespayload, der knyttes til hele batchen. Felterne er `kind` og `data`.
- `ExtraKind`: Enum for udvidelsestyper. Omfatter aktuelt `CaptchaAnswer` samt konverteringsmetoden `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: Bytekonstant for udvidelsestypen med captcha-svar.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Standardgrænser for henholdsvis antal kald pr. batch, maksimal parameterlængde og samlet forespørgselsbodystørrelse.

### Responsframes og tilstandsmaskine

- `Frame(call_id, state, payload)`: Struktur for et enkelt RPC-responsframe. Formatet er `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: Kod til `Bytes` eller tilføj direkte til `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Afkod ét frame fra et angivet offset, eller afkod et zero-copy-slice af payloaden. Returnerer offset til næste frame.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Afkod alle responsframes, eller iterér frame for frame med en callback (afbrydes, når callbacken returnerer `false`).
- `State`: Enum for framestatus. Omfatter `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` og `MiddlewareErr`. Tilbyder `to_byte()`, `from_byte(b)` og `is_terminal()`.
- `FrameError`: Fejltype ved frameafkodning. Omfatter `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` samt `message()`.
