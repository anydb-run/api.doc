# hix/wire

`hix` – definisjon av binær linjeprotokoll for RPC og bibliotek for koding og avkoding av nullkopierte ramar.

Definerer linjeformatet for klientens batchforespurnader `CallLi` (koda med `icode`) og serverens strøymde svarramar `Frame`. Innebygd koding og avkoding av teiknfrie, variabelt lange heiltal med LEB128, kartlegging av statusenumerasjonar og validering av batchgrenser.

Implementasjonen av køyringstidsskjedulering finst i [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Brukardøme

Ta inn i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Lag ein batchforespurnad, valider han og kod/avkod svarramane:

```moonbit
// Lag eit batchkall med utvida data og valider grensene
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

// Kod og iterer strøymt over svarramane
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Grensesnittsskildring

### Batchforespurnader og utvidingar

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Skildring av eit batchkall som følgjer med éin HTTP-forespurnad. Støttar validering av at parametrane er lovlege med `icode_encode()`, `icode_decode(bytes, limit?)` og `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: Utvida nyttelast som blir lagd til heile batchen av forespurnader. Felta er `kind` og `data`.
- `ExtraKind`: Enumerasjon for utvidingstypar. Tilbyr for tida `CaptchaAnswer` og konverteringsmetoden `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: Bytekonstant for utvidingstypen CAPTCHA-svar
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Standardgrenser for høvesvis talet på kall i éin batch, lengda på éin parameter og den totale storleiken på førespurnadsbodyen.

### Svarramar og tilstandsautomat

- `Frame(call_id, state, payload)`: Struktur for éi RPC-svarramme. Formatet er `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: Kodar til `Bytes` eller skriv direkte til slutt i `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Dekodar éi ramme frå ei gjeven forskyving, eller lagar eit nullkopiert slice av nyttelasta, og returnerer forskyvinga til neste ramme.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Dekodar alle svarramane eller går gjennom dei med callback per ramme (avbryt tidleg dersom callbacken returnerer `false`).
- `State`: Enumerasjon for rammestatusar, med `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` og `MiddlewareErr`. Tilbyr `to_byte()`, `from_byte(b)` og `is_terminal()`.
- `FrameError`: Feiltype ved avkoding av ramar. Inneheld `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` og `message()`.
