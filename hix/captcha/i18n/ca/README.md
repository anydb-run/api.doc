# hix/captcha

Middleware de verificació per clic i encapsulament del protocol de línia per al servidor RPC `hix`.

Després de muntar el middleware de rutes HTTP, gestiona automàticament l'enviament de preguntes a `POST /captcha` i, quan la funció de processament RPC crida `extract_captcha`, descodifica les coordenades dels clics de l'usuari a partir de la càrrega útil ampliada de les sol·licituds en lot, invoca la verificació subacent i, en cas d'error o absència, envia automàticament una nova pregunta i un marc d'estat `Captcha`.

El motor subacent de verificació per partícules es troba a [captcha](https://github.com/anydb-run/api/tree/main/captcha); l'emmagatzematge sense estat de llavors basat en Valkey/Redis, a [hix/captcha/vk](https://github.com/anydb-run/api/tree/main/hix/captcha/vk).

## Exemple d'ús

Importeu-lo a `moon.pkg`:

```moonbit
import {
  "anydb/api/captcha" @cap_core,
  "anydb/api/hix/captcha",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Munteu el middleware de verificació i extraieu i verifiqueu les dades als punts d'extrem RPC protegits:

```moonbit
// Inicialitzeu la instància subacent de verificació i munteu el middleware (per defecte, escolta POST /captcha)
let salt = Bytes::make(@cap_core.SALT_LEN, b'\x42')
let cap = try! @cap_core.Captcha(@cap_core.MemStore(), salt)
let app = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(@captcha.CaptchaLayer(cap))

// Crida l'extractor dins de les interfícies RPC que requereixin verificació humà-màquina
let _verified : @captcha.Captcha = @captcha.extract_captcha(ctx)
```

## Documentació de les interfícies

### Middleware i extractor

- `DEFAULT_CAPTCHA_PATH`: ruta predeterminada per generar reptes: `"/captcha"`
- `MAX_CLICK_ANSWER_BYTES`: mida màxima permesa en bytes de la càrrega útil ampliada de les respostes de clic
- `CaptchaLayer(cap, path?)`: implementa `@srv.Layer`, intercepta `POST <path>`, retorna un repte codificat amb `icode` i estableix `Cache-Control: no-store`; alhora, injecta el backend de verificació als RPC posteriors
- `Captcha()`: tipus que indica que la verificació s'ha superat
- `extract_captcha(ctx)`: descodifica la resposta de clic de `ctx.captcha_answer()` i la verifica (només es verifica una vegada per lot); si falta o la verificació falla, genera un repte nou i llança un `Status(Captcha, ...)` amb la càrrega útil codificada

### Ajuda per al protocol de línia i la codificació

- `Seed16(bytes)` / `Seed16::try_new(bytes)`: tipus d'embolcall per a llavors de verificació de 16 bytes de longitud fixa
- `WireKind` / `WireRound` / `WireChallenge`: estructures del protocol de línia de reptes alineades amb `Captcha.hix` del front-end, compatibles amb `icode_encode()` i `icode_decode(bytes, limit?)`
- `ClickAnswer`: estructura de la resposta enviada pel front-end, que inclou `seed` i un array de coordenades `clicks`
- `encode_challenge(ch)`: converteix `@captcha.Challenge` en `WireChallenge` i el codifica en bytes
- `decode_click_answer(bytes)`: descodifica la resposta del client i retorna `(seed, Array[@captcha.Click])`
