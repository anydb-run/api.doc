# hix/captcha

Envolventes de middleware de captcha de selección de puntos e protocolo de liña para o servidor RPC `hix`.

Tras montar o middleware de enrutamento HTTP, xestiona automaticamente o envío de capturas mediante `POST /captcha`, e cando a función de procesamento RPC chama a `extract_captcha`, descodifica desde a carga útil estendida da solicitude por lotes as coordenadas dos clics do usuario, chama á comprobación subxacente e, en caso de fallo ou ausencia, envía automaticamente unha nova captura e un fotograma de estado `Captcha`.

O motor subxacente de captcha de partículas está descrito en [captcha](https://github.com/anydb-run/api/tree/main/captcha); o almacenamento sen estado de sementes baseado en Valkey/Redis está en [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Exemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Montar o middleware de captcha e extraer a verificación nos puntos finais RPC protexidos:

```moonbit
// Inicializar a instancia subxacente de captcha e montar o middleware (por defecto, escoita en POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Chamar ao extractor dentro das interfaces RPC que requiren verificación humano-máquina
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Descrición das interfaces

### Middleware e extractor

- `DEFAULT_CAPTCHA_PATH`: ruta predeterminada para xerar desafíos: `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: tamaño máximo permitido en bytes para a carga útil estendida coa resposta do clic
- `CaptchaLayer(cap, path?)`: implementa `@srv.Layer`, intercepta `POST <path>`, devolve un desafío codificado con `icode` e establece `Cache-Control: no-store`, ao mesmo tempo que inxecta o backend de verificación para o RPC seguinte
- `Captcha()`: tipo de marcador para indicar que a verificación de captcha foi superada
- `extract_captcha(ctx)`: descodifica a resposta do clic desde `ctx.captcha_answer()` e compróbaa (só se realiza unha comprobación por lote); se falta ou a comprobación falla, xera un novo desafío e lanza un `Status(Captcha, ...)` cunha carga útil codificada

### Asistencia para o protocolo de liña e a codificación

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tipo envolvente para sementes de captcha de 16 bytes de lonxitude fixa
- `WireKind` / `WireRound` / `WireChallenge`: estruturas do protocolo de liña para desafíos, alineadas con `Captcha.hix` do frontend, que admiten `icode_encode()` e `icode_decode(bytes, limit?)`
- `ClickAnswer`: estrutura da resposta enviada polo frontend, que inclúe `seed` e un array de coordenadas `clicks`
- `encode_challenge(ch)`: converte `@captcha.Challenge` en `WireChallenge` e codíficao en bytes
- `decode_click_answer(bytes)`: descodifica a resposta do cliente e devolve `(seed, Array[@captcha.Click])`
