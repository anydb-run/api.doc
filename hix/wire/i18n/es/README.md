# hix/wire

`hix` Definición del protocolo binario de línea RPC y biblioteca de codificación/decodificación de tramas con cero copias.

Define el formato de línea para las solicitudes por lotes del cliente `CallLi` (codificadas con `icode`) y las tramas de respuesta en flujo del servidor `Frame`. Incluye codificación/decodificación de enteros sin signo de longitud variable LEB128, mapeo de enumeraciones de estado y verificación de límites de procesamiento por lotes.

La implementación de la planificación en tiempo de ejecución se encuentra en [hix/core](https://github.com/anydb-run/api/tree/main/hix/core).

## Ejemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/buf",
  "anydb/api/hix/wire",
}
```

Construir la verificación de solicitudes por lotes y codificar/decodificar tramas de respuesta:

```moonbit
// Construir una llamada por lotes con datos adicionales y verificar los límites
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

// Codificar y recorrer en flujo las tramas de respuesta
let out = @buf.ByteBuf()
@wire.Frame(1U, Ok, b"hello").encode_into(out)
@wire.Frame(2U, StreamItem, b"part").encode_into(out)

let frames = @wire.decode_frames(out.to_bytes())
@wire.iter_frames_view(out.to_bytes(), (call_id, state, payload_view) => {
  ignore((call_id, state, payload_view))
  true
})
```

## Descripción de la interfaz

### Solicitudes por lotes y extensiones

- `CallLi(id_li, func_li, arg_li, extra_li?)`: descripción de las llamadas por lotes incluidas en una única solicitud HTTP. Admite la verificación de validez de los parámetros mediante `icode_encode()`, `icode_decode(bytes, limit?)` y `check(batch_limit?, max_arg_len?, max_body_len?)`.
- `CallExtra(ExtraKind, Bytes)`: carga útil adicional adjunta a todo el lote de solicitudes. Sus campos son `kind` y `data`.
- `ExtraKind`: enumeración de tipos de extensión. Actualmente incluye `CaptchaAnswer` y el método de conversión `to_byte()`.
- `EXTRA_CAPTCHA_ANSWER`: constante de bytes para el tipo de extensión de respuesta de captcha.
- `DEFAULT_BATCH_LIMIT` / `DEFAULT_MAX_ARG_LEN` / `DEFAULT_MAX_BODY_LEN`: límites predeterminados para el tamaño máximo de un lote de llamadas, la longitud máxima de un parámetro y el tamaño total del cuerpo de la solicitud.

### Tramas de respuesta y máquina de estados

- `Frame(call_id, state, payload)`: estructura de una trama de respuesta RPC individual. Su formato es `varint(call_id) | state(1B) | varint(len) | payload`.
- `Frame::encode()` / `Frame::encode_into(buf)`: codifica en `Bytes` o añade directamente los datos a `@buf.ByteBuf`.
- `Frame::decode(view, pos)` / `Frame::decode_view(view, pos)`: decodifica una única trama desde un desplazamiento especificado o un fragmento de carga útil sin copias, y devuelve el desplazamiento de la siguiente trama.
- `decode_frames(view)` / `iter_frames_view(view, on_frame)`: decodifica todas las tramas de respuesta o las recorre mediante una función de devolución de llamada por trama (se interrumpe si la función de devolución de llamada devuelve `false`).
- `State`: enumeración de estados de las tramas, que incluye `Ok`, `StreamItem`, `StreamEnd`, `Err`, `Captcha`, `NeedSignin`, `NoPermission`, `RateLimit`, `Timeout`, `MissFunc`, `ArgsInvalid`, `BatchLimit`, `Internal` y `MiddlewareErr`. Proporciona `to_byte()`, `from_byte(b)` e `is_terminal()`.
- `FrameError`: tipo de error de decodificación de tramas. Incluye `Truncated`, `Overflow`, `NonMinimalVarint`, `BadState(Byte)` y `message()`.
