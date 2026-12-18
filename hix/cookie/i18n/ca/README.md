# hix/cookie

Middleware d'emissió de Cookies de dispositiu sense estat (nom per defecte `i`), renovació automàtica i extracció asincrònica de la identitat de l'usuari.

Cada identificador de dispositiu s'codifica com a cadena base64url de 26 caràcters a partir de 16 bytes d'aleatoritat criptogràfica i 3 bytes de dies d'emissió. A la primera visita, s'emet automàticament un Cookie `HttpOnly` de llarga durada; en arribar a l'interval de renovació, es realitza una renovació en rotació automàtica, i es suporta la càrrega diferida sota demanda de l'ID de sessió de l'usuari.

Si cal extreure automàticament el domini registrable (eTLD+1) a partir de la Llista de Sufígens Públics per compartir Cookies entre subdominis, combineu-lo amb [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Exemple d'ús

Importeu a `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configureu el middleware i extreu la identitat del dispositiu i de l'usuari a la funció de gestió de RPC:

```moonbit
// Construeix el middleware amb el callback de consulta de la identitat de l'usuari
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Retorna 0UL per a visitants; no zero indica un ID d'usuari autenticat
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extreu sota demanda a la funció de gestió de RPC (els resultats es memoitzen automàticament dins del mateix lot)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Descripció de la interfície

### Middleware i política de domini

- `CookieI()`: construeix el middleware de Cookie de dispositiu per defecte (nom `"i"`, només domini actual, renovació per defecte de 12 dies)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: construeix i munta el callback asincrònic de resolució de la identitat de l'usuari; el segon rep addicionalment `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: configura el nom del Cookie, la política de domini, l'atribut `Secure` i si es confia en `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: estableix el interval de renovació i la font de l'horari
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: estableix o substitueix el resolució asincrònic de la identitat de l'usuari en una instància existent
- `CookieI::wrap(next)`: implementa `@srv.Layer`, injecta el identificador del dispositiu i el callback de consulta a les propietats de la petició i escriu `Set-Cookie` sota demanda
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: defineix una política de `Domain` de només host, domini fix o resolució personalitzada

### Extracció de la identitat i tipus de dades

- `extract_device(ctx)`: extreu el `DeviceId` del lot actual; si no s'ha muntat el middleware, genera provisionalment un nou identificador
- `extract_guest_uid(ctx)`: crida el callback de consulta configurat per extreure el `GuestUid` (`0` si no hi ha sessió iniciada) i comparteix la memòria cau dins del lot amb `extract_uid`
- `extract_uid(ctx)`: extreu el `Uid` de l'usuari autenticat; si la consulta retorna `0`, llança un error d'estat `NeedSignin`
- `DeviceId`: ofereix `to_bytes()`, `to_base64()` (clau de ruta de 22 caràcters), `is_new()` i `is_renewed()`
- `Uid` / `GuestUid`: tipus envoltador de la identitat de l'usuari; l'identificador `UInt64` s'obté mitjançant `val()`
- `CookieError`: error de validació de configuració, inclou `BadDomain`, `BadName` i `message()`

### Codificació i constants auxiliars

- `b64url_encode(data)` / `b64url_decode(str)`: codificació i decodificació base64url sense empaquetament
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: funcions auxiliars de normalització i validació sintàctica de dominis
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: constants del nom per defecte del Cookie, segons de renovació per defecte, nombre de bytes de l'identificador de dispositiu i límit de validesa
