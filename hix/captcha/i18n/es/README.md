# hix/captcha

Middleware de captcha de clic y encapsulación de protocolo de línea para el servidor RPC `hix`.

Tras montar el middleware de enrutamiento HTTP, gestiona automáticamente el envío de preguntas mediante `POST /captcha`; cuando la función de procesamiento RPC llama a `extract_captcha`, decodifica las coordenadas de clic del usuario desde la carga útil extendida de la solicitud por lotes, invoca la verificación subyacente y, en caso de fallo o ausencia, envía automáticamente una nueva pregunta y un fotograma de estado `Captcha`.

El motor subyacente de captcha de partículas se encuentra en [captcha](https://github.com/anydb-run/api/tree/main/captcha); el almacenamiento sin estado de semillas basado en Valkey/Redis, en [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montar el middleware de captcha y extraer la verificación en los puntos finales RPC protegidos:

```moonbit
// Inicializar la instancia subyacente de captcha y montar el middleware (escucha por defecto en POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Llamar al extractor dentro de las interfaces RPC que requieran verificación humano-máquina
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Descripción de la interfaz

### Middleware y extractor

- `DEFAULT_CAPTCHA_PATH`: ruta predeterminada para la generación de desafíos `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: tamaño máximo permitido en bytes para la carga útil extendida de la respuesta de clic
- `CaptchaLayer(cap, path?)`: implementa `@srv.Layer`, intercepta `POST <path>`, devuelve un desafío codificado en `icode` y establece `Cache-Control: no-store`; además inyecta el backend de verificación para el RPC subsiguiente
- `Captcha()`: tipo de marcador para indicar que el captcha ha sido superado
- `extract_captcha(ctx)`: decodifica y verifica la respuesta de clic desde `ctx.captcha_answer()` (solo se verifica una vez por lote); si falta o la verificación falla, genera un nuevo desafío y lanza un `Status(Captcha, ...)` con la carga útil codificada

### Protocolo de línea y auxiliares de codificación

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tipo envolvente para semillas de captcha de 16 bytes fijos
- `WireKind` / `WireRound` / `WireChallenge`: estructuras del protocolo de línea para desafíos, alineadas con `Captcha.hix` del frontend, compatibles con `icode_encode()` y `icode_decode(bytes, limit?)`
- `ClickAnswer`: estructura de la respuesta enviada por el frontend, que incluye `seed` y un array de coordenadas `clicks`
- `encode_challenge(ch)`: convierte un `@captcha.Challenge` en `WireChallenge` y lo codifica en bytes
- `decode_click_answer(bytes)`: decodifica la respuesta del cliente y devuelve `(seed, Array[@captcha.Click])`
