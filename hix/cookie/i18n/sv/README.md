# hix/cookie

Statlöst enhets-Cookie-mellanlager (standardnamn `i`) för utfärdande, automatisk förnying och asynkron extraktion av användaridentitet.

Varje enhetsidentifierare representeras som en 26 teckens base64url-sträng, koderad från 16 bytes kryptografiskt slumpdata och 3 bytes för utfärdningsdagar. Vid första besök utfärdas automatiskt en `HttpOnly`-Cookie med lång giltighetstid, rullande förnying sker automatiskt när förnyingsintervallet nås, och latthämtning av användarsession-ID efter behov stödjs.

För att automatiskt extrahera registrerbar domän eTLD+1 baserat på Public Suffix List för Cookie-delning över undomäner, kombinera med [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Exempel på användning

Importera i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurera mellanlagret och extrahera enhets- och användaridentitet i RPC-hanteringstrukturer:

```moonbit
// Konstruera mellanlagret med användaridentitetsfråge-återrop
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Återvänder 0UL för gäst, icke-noll för inloggad användar-ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extrahera efter behov i RPC-hanteringstrukturer (resultat cachelagras automatiskt inom samma batch)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## API-beskrivning

### Mellanlager och domänpolicy

- `CookieI()`: Konstruerar det statlösa standardenhets-Cookie-mellanlagret (namn `"i"`, endast aktuell domän, standardfornyingsintervall 12 dagar)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Konstruerar och monterar asynkron användaridentitetsupplösning-återrop; den senare mottar dessutom `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfigurerar Cookie-namn, domänpolicy, `Secure`-egenskap samt om `X-Forwarded-Host` ska litas på
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Ställer in förnyingsintervall och klockkälla
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Ställer in eller byter ut den asynkrona användaridentitetsupplösaren för en befintlig instans
- `CookieI::wrap(next)`: Implementerar `@srv.Layer`, injicerar enhetsidentifierare och frågeåterrop i requestegenskaper och skriver till `Set-Cookie` efter behov
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definierar `Domain`-policy för Host-Only, fast domän eller anpassad upplösning

### Identitetsextraktion och datatyper

- `extract_device(ctx)`: Extraherar `DeviceId` för aktuell batch; genererar tillfälligt en ny identifierare om inget mellanlager är monterat
- `extract_guest_uid(ctx)`: Anropar den konfigurerade frågeåterroappen för att extrahera `GuestUid` (`0` om inte inloggad) och delar batchcache med `extract_uid`
- `extract_uid(ctx)`: Extraherar `Uid` för inloggad användare; kastar `NeedSignin`-statusfel om frågan returnerar `0`
- `DeviceId`: Bjuder på `to_bytes()`, `to_base64()` (22 teckens routingnyckel), `is_new()` och `is_renewed()`
- `Uid` / `GuestUid`: Inkapslingsdatatyper för användaridentitet; hämta `UInt64`-identifieraren med `val()`
- `CookieError`: Konfigurationsvalideringsfel, innehåller `BadDomain`, `BadName` och `message()`

### Kodning och konstanter

- `b64url_encode(data)` / `b64url_decode(str)`: base64url-kodning/avkodning utan padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Hjälpfunktioner för domännormalisering och syntaktisk validering
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Standardnamn för Cookie, standardfornyningstid i sekunder, byteantal för enhetsidentifierare och maximal giltighetstid
