# hix/cookie

Intermediate para a emisión, renovación automática e extracción asíncrona da identidade de usuario dunha cookie de dispositivo sen estado (nome por defecto `i`).

Cada identificador de dispositivo codifícase como unha cadea base64url de 26 caracteres a partir dun número aleatorio criptográfico de 16 bytes e 3 bytes de días de emisión; na primeira visita emítense automaticamente unha cookie `HttpOnly` de lonxo prazo, ao acadar o intervalo de renovación realízase unha renovación rodante automática e, ademais, permítese o cargamento diferido baixo demanda do ID de sesión de usuario.

Se desexa extrair automaticamente o dominio rexistrable eTLD+1 en base á lista de sufixos públicos para compartir a cookie entre subdominios, utilícese en conxunción con [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Exemplos de uso

Importar en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configurar a intermediate e extraer a identidade de dispositivo e de usuario na función de tratamento RPC:

```moonbit
// Constrúese a intermediate cunha devolución de chamada de consulta da identidade de usuario
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Devolver 0UL indica un visitante; un valor non cero indica o ID de usuario con sesión iniciada
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extracción baixo demanda na función de tratamento RPC (os resultados do mesmo lote cházanse automaticamente en caché)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Descrición da interface

### Intermediate e estratexia de dominio

- `CookieI()`: constrúe a intermediate de cookie de dispositivo por defecto (nome `\"i\"`, só o dominio actual, renovación predeterminada de 12 días)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: constrúe e monta a devolución de chamada asíncrona de resolución da identidade de usuario; a segunda recibe ademais `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: configura o nome da cookie, a estratexia de dominio, a propiedade `Secure` e se se fía en `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: define o intervalo de renovación e a fonte do reloxo
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: establece ou substitúe o resolutor asíncrono da identidade de usuario nunha instancia existente
- `CookieI::wrap(next)`: implementa `@srv.Layer`, inxeita o identificador de dispositivo e a devolución de chamada de consulta nas propiedades da solicitude e escribe `Set-Cookie` baixo demanda
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: define unha estratexia de `Domain` tipo Host-Only, dominio fixo ou resolución personalizada

### Extracción de identidade e tipos de datos

- `extract_device(ctx)`: extrae o `DeviceId` do lote actual; se non hai ningunha intermediate montada, xérase temporaneamente un novo identificador
- `extract_guest_uid(ctx)`: chama á devolución de chamada de consulta configurada para extraer o `GuestUid` (sen sesión iniciada é `0`) e comparte a caché do lote con `extract_uid`
- `extract_uid(ctx)`: extrae o `Uid` do usuario con sesión iniciada; se a consulta devolve `0`, illa un erro de estado `NeedSignin`
- `DeviceId`: ofrece `to_bytes()`, `to_base64()` (chave de encamiñamento de 26 caracteres), `is_new()` e `is_renewed()`
- `Uid` / `GuestUid`: tipos envolventes da identidade de usuario; obtense o identificador `UInt64` mediante `val()`
- `CookieError`: erro de validación de configuración; inclúe `BadDomain`, `BadName` e `message()`

### Codificación e constantes auxiliares

- `b64url_encode(data)` / `b64url_decode(str)`: codificación e decodificación base64url sen recheo
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: funcións auxiliares para a normalización de dominio e a validación sintáctica
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: constantes para o nome por defecto da cookie, os segundos de renovación predeterminados, a lonxitude en bytes do identificador de dispositivo e o límite de tempo de validez
