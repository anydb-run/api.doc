# hix/wire

`hix` Definisjon av binær linjeprotokoll for RPC og bibliotek for kodning/avkoding av nullkopierte rammer.

Definerer linjeformatet for klientens batchforespørsler `CallLi` (kodet med `icode`) og serverens strømningsrammer `Frame`. Inkluderer kodning/avkoding av tegnede variabeltlange heltall med LEB128, kartlegging av statusenumerasjoner og validering av batchgrenser.

Se [hix/core](https://github.com/anydb-run/api/tree/main/hix/core) for implementasjon av kjøretidsskjedulering.

## Bruksempel

Inkluder i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Konstruer batchforespørsler, valider dem og kod/avkod svarrammer:

```moonbit
// Konstruer en batchkall med utvidelsesdata og valider grensene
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

// Kod og iterer strømmet over svarrammer
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Grensesnittsdokumentasjon

### Batchforespørsler og utvidelser

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Beskrivelse av et batchkall som sendes i én HTTP-forespørsel. Støtter validering av parameterne med `icode_encode()`, `icode_decode(bytes, limit?)` og `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Ekstra nyttelast som legges ved hele batchforespørselen. Feltene er `kind` og `data`
- `ExtraKind`: Enumerasjon for utvidelsestyper. Tilbyr for tiden `CaptchaAnswer` og metoden `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: Bytekonstant for utvidelsestypen med svar på CAPTCHA
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Standardgrenser for antall kall per batch, lengden på enkeltparametere og den totale størrelsen på forespørselsinnholdet

### Svarrammer og tilstandsautomater

- `Frame(call_id, state, payload)`: Struktur for én RPC-svarsramme. Formatet er `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Kod rammen til `Bytes` eller skriv den direkte til `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Avkod én ramme fra en gitt forskyvning eller en nullkopiert nyttelastseksjon. Returnerer posisjonen til neste ramme.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Avkod alle svarrammer eller iterer over dem med en callback som anropes for hver ramme (stanser tidlig dersom callbacken returnerer `false`)
- `State`: Enumerasjon for rammestatuser. Omfatter `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` og `MiddlewareErr`. Tilbyr `to_byte()`, `from_byte(b)` og `is_terminal()`
- `FrameError`: Feiltype ved avkoding av rammer. Omfatter `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` og `message()`
