# hix/wire

Definición do protocolo binario de comunicacións RPC de `hix` e biblioteca de codificación e decodificación de fotogramas sen copias.

Define os formatos de comunicación das solicitudes por lotes do cliente `CallLi` (codificación `icode`) e dos fotogramas de resposta en fluxo do servidor `Frame`, con codificación e decodificación LEB128 integradas para enteiros sen signo de lonxitude variable, correspondencias de enumeracións de estado e validación dos límites do procesamento por lotes.

A implementación da planificación en tempo de execución está en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construír e validar solicitudes por lotes, e codificar e decodificar fotogramas de resposta:

```moonbit
// Construír chamadas por lotes con datos de extensión e validar os límites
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

// Codificar e percorrer en fluxo os fotogramas de resposta
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Descrición das interfaces

### Solicitudes por lotes e extensións

- `CallLi(id_li, func_li, arg_li, extra_li?)`: descrición das chamadas por lotes incluídas nunha única solicitude HTTP; admite `icode_encode()`, `icode_decode(bytes, limit?)` e a validación dos parámetros con `check(batch_limit?, max_arg_len?, max_body_len?)`
- `CallExtra(ExtraKind, Bytes)`: carga útil de extensión anexada a toda a solicitude por lotes, cos campos `kind` e `data`
- `ExtraKind`: enumeración de tipos de extensión; actualmente ofrece `CaptchaAnswer` e o método de conversión `to_byte()`
- `EXTRA_CAPTCHA_ANSWER`: constante de byte para o tipo de extensión de resposta ao CAPTCHA
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: límites predeterminados do número de chamadas por lote, da lonxitude de cada argumento e do tamaño total do corpo da solicitude

### Fotogramas de resposta e máquina de estados

- `Frame(call_id, state, payload)`: estrutura dun fotograma de resposta RPC individual, co formato `varint(call_id) | state(1B) | varint(len) | payload`
- `Frame::encode()` / `Frame::encode_into(buf)`: codifica en `Bytes` ou engade directamente o resultado a `@buf.ByteBuf`
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: decodifica un único fotograma desde o desprazamento indicado ou obtén un segmento da carga útil sen copias, e devolve o desprazamento do seguinte fotograma
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: decodifica todos os fotogramas de resposta ou percorreos cunha función de retrochamada por fotograma (remata anticipadamente cando a retrochamada devolve `false`)
- `State`: enumeración de estados do fotograma, con `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` e `MiddlewareErr`; ofrece `to_byte()`, `from_byte(b)` e `is_terminal()`
- `FrameError`: tipo de erro de decodificación de fotogramas; inclúe `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` e `message()`
