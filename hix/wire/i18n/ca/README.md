# hix/wire

`hix` Definició del protocol binari de línia RPC i biblioteca de codificació/descodificació de trames sense còpia.

Defineix el format de línia de les sol·licituds en lots del client `CallLi` (codificades amb `icode`) i les trames de resposta en flux del servidor `Frame`; incorpora codificació i descodificació d'enters sense signe de longitud variable LEB128, mapeig d'enumeracions d'estat i comprovació dels límits de processament per lots.

La implementació de la planificació en temps d'execució es troba a [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construïu la comprovació de la sol·licitud en lots i codifiqueu/descodifiqueu les trames de resposta:

```moonbit
// Construeix una crida en lots que inclou dades extres i comprova'n els límits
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

// Codifica i recorre en flux les trames de resposta
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Documentació de la interfície

### Sol·licituds en lots i extensions

- `CallLi(id_li, func_li, arg_li, extra_li?)`: descripció de les crides en lots incloses en una única sol·licitud HTTP; admet la comprovació de validesa dels paràmetres mitjançant `icode_encode()`, `icode_decode(bytes, limit?)` i `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: càrrega útil extres associada a tota la sol·licitud en lots; els camps són `kind` i `data`
- `ExtraKind`: enumeració dels tipus d'extensió; actualment ofereix `CaptchaAnswer` i el mètode de conversió `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: constant de bytes per al tipus d'extensió de resposta al captxa
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: límits per defecte per a les crides per lot, la longitud màxima d'un paràmetre i la mida total del cos de la sol·licitud

### Trames de resposta i màquina d'estats

- `Frame(call_id, state, payload)`: estructura d'una trama de resposta RPC; el format és `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: codifica la trama com a `Bytes` o l'afegeix directament a `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: descodifica una única trama des d'un desplaçament determinat o obté una vista sense còpia de la càrrega útil; retorna el desplaçament de la trama següent
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: descodifica totes les trames de resposta o les recorre mitjançant una funció de retrocrida per trama (s'interromp si la retrocrida retorna `false`)
- `State`: enumeració dels estats de les trames, que inclou `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` i `MiddlewareErr`; ofereix `to_byte()`, `from_byte(b)` i `is_terminal()`
- `FrameError`: tipus d'error durant la descodificació de trames; inclou `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` i `message()`
