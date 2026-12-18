# hix/wire

`hix` Definition av binärt RPC-protokoll samt bibliotek för kodning/avkodning av zero-copy-ramar.

Definierar protokollformat för klientens batchanrop `CallLi` (kodade med `icode`) och serverns strömmade svarsramar `Frame`, med inbyggd kodning/avkodning av osignerade variabelt långa heltal (LEB128), mappning av statusuppräkningar samt validering av batchgränser.

Körningsschemaläggningens implementering: se [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Användarexempel

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Skapa validering för batchanrop samt koda/avkoda svarsramar:

```moonbit
// Skapa ett batchanrop med utökad data och validera gränser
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

// Koda och iterera strömmade svarsramar
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Gränssnittsbeskrivning

### Batchanrop och utökningar

- `CallLi(id_li, func_li, arg_li, extra_li?)`: Beskrivning av batchanrop som skickas i en enskild HTTP-förfrågan, stöder validering med `icode_encode()`, `icode_decode(bytes, limit?)` samt `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: Utökad nyttolast som bifogas hela batchanropet, fälten är `kind` och `data`
- `ExtraKind`: Uppräkning för utökningstyper, för närvarande tillhandahålls `CaptchaAnswer` samt metoden `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: Bytekonstant för utökningstypen med lösenordsfrågesvar
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: Standardgränser för antal anrop per batch, längd per parameter respektive total längd på förfrågans kropp

### Svarsramar och tillståndsmaskin

- `Frame(call_id, state, payload)`: Struktur för en enskild RPC-svarsram, formatet är `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: Kodar till `Bytes` eller skriver direkt till `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: Avkodar en enskild ram från given offset eller skapar en zero-copy-slice av nyttolasten, returnerar offseten till nästa ram
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: Avkodar alla svarsramar eller itererar med callback (avbryts i förtid om callback returnerar `false`)
- `State`: Uppräkning för ramstatus, innehåller `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal`, `MiddlewareErr`, med methoderna `to_byte()`, `from_byte(b)` samt `is_terminal()`
- `FrameError`: Feltyp vid avkodning av ramar, innehåller `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` samt `message()`
