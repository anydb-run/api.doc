# hix/cookie

Middleware para emisión de cookies de dispositivos sin estado (nombre predeterminado `i`), renovación automática y extracción asíncrona de identidad de usuario.

Cada identificador de dispositivo se codifica como una cadena base64url de 26 caracteres a partir de 16 bytes de aleatoriedad criptográfica y 3 bytes de días de emisión. En la primera visita se emite automáticamente una Cookie de larga duración `HttpOnly`; al alcanzar el intervalo de renovación se renueva de forma rotativa, y se admite la carga perezosa bajo demanda del ID de sesión de usuario.

Para extraer automáticamente el dominio registrable eTLD+1 basado en la lista de sufijos públicos y compartir la Cookie entre subdominios, utilice [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Ejemplo de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configurar el middleware y extraer la identidad del dispositivo y del usuario en la función de manejo de RPC:

```moonbit
// Construir un middleware con un callback de consulta de identidad de usuario
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Devolver 0UL indica invitado; un valor no cero indica un ID de usuario autenticado
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extraer bajo demanda en la función de manejo de RPC (los resultados se almacenan en caché automáticamente dentro del mismo lote)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Descripción de la interfaz

### Middleware y política de dominio

- `CookieI()`: Construye el middleware de Cookie de dispositivo predeterminado (nombre `"i"`, solo dominio actual, renovación predeterminada de 12 días)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Construyen y montan un callback asíncrono de resolución de identidad de usuario; el segundo recibe además `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Configura el nombre de la Cookie, la política de dominio, el atributo `Secure` y si se confía en `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Establece el intervalo de renovación y la fuente de reloj
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Establece o sustituye el resolver asíncrono de identidad de usuario para una instancia existente
- `CookieI::wrap(next)`: Implementa `@srv.Layer`, inyecta el identificador de dispositivo y el callback de consulta en las propiedades de la solicitud y escribe `Set-Cookie` bajo demanda
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Define la estrategia `Domain` de Host-Only, dominio fijo o resolución personalizada

### Extracción de identidad y tipos de datos

- `extract_device(ctx)`: Extrae el `DeviceId` del lote actual; si no hay middleware montado, genera temporalmente un nuevo identificador
- `extract_guest_uid(ctx)`: Invoca el callback de consulta configurado para extraer `GuestUid` (`0` si no está autenticado) y comparte la caché dentro del lote con `extract_uid`
- `extract_uid(ctx)`: Extrae el `Uid` del usuario autenticado; si la consulta devuelve `0`, lanza un error de estado `NeedSignin`
- `DeviceId`: Ofrece `to_bytes()`, `to_base64()` (clave de enrutamiento de 22 caracteres), `is_new()` e `is_renewed()`
- `Uid` / `GuestUid`: Tipos envoltorio de identidad de usuario; se obtiene el identificador `UInt64` mediante `val()`
- `CookieError`: Error de validación de configuración; incluye `BadDomain`, `BadName` y `message()`

### Codificación y constantes auxiliares

- `b64url_encode(data)` / `b64url_decode(str)`: Codificación y decodificación base64url sin relleno
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Funciones auxiliares de normalización de dominio y validación de sintaxis
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Constantes de nombre predeterminado de Cookie, segundos de renovación predeterminados, longitud en bytes del identificador de dispositivo y límite de vida útil
