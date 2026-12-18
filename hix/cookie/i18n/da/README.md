# hix/cookie

Middleware til udstedelse, automatisk fornyelse og asynkron brugeridentitetsudtrækning af stateless enhedscookies (standardnavn `i`).

Hver enhedsidentifikation kodes som en base64url-streng på 26 karakterer ud fra 16 bytes kryptografisk tilfældighed og 3 bytes udstedelsesdage. Ved første besøg udstedes automatisk en `HttpOnly`-cookie med lang gyldighed, som automatisk fornyes rullende, når fornyelsesintervallet er nået, og der understøttes samtidig træg indlæsning af bruger-session-ID efter behov.

Hvis du automatisk skal udtrække det registrerbare domæne (eTLD+1) baseret på den offentlige suffiksliste for at dele cookies tværs ad underdomæner, skal du bruge [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Brugseksempler

Importér i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurér middleware'et og udtræk enheds- og brugeridentitet i RPC-behandlefunktioner:

```moonbit
// Opret middleware med brugeridentitetssøgekalback
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Returnér 0UL for gæst, ikke-nul for logget ind bruger-ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Udtræk efter behov i RPC-behandlefunktion (resultater i samme batch caches automatisk)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Grænsefladebeskrivelse

### Middleware og domænestrategi

- `CookieI()`: Konstruér standard enhedscookie-middleware (navn `"i"`, kun aktuelt domæne, standardfornyelse på 12 dage)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Konstruér og tilknyt asynkron brugeridentitetsopsløsningskalback, sidstnævnte modtager yderligere `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfigurér cookienavn, domænestrategi, `Secure`-egenskab og om `X-Forwarded-Host` skal betroes
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Indstil fornyelsesinterval og urekilde
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Indstil eller erstat asynkron brugeridentitetsopsløser for eksisterende instans
- `CookieI::wrap(next)`: Implementerer `@srv.Layer`, injicerer enhedsidentifikation og søgekalback i anmodningsegenskaber og skriver `Set-Cookie` efter behov
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definerer `Domain`-strategi for Host-Only, fast domæne eller brugerdefineret opsløsning

### Identitetsudtrækning og datatyper

- `extract_device(ctx)`: Udtrækker `DeviceId` for aktuelt batch, genererer midlertidig ny identifikation hvis middleware ikke er tilknyttet
- `extract_guest_uid(ctx)`: Kallder den konfigurerede søgekalback for at udtrække `GuestUid` (`0` hvis ikke logget ind) og deler batch-cache med `extract_uid`
- `extract_uid(ctx)`: Udtrækker `Uid` for logget ind bruger, kaster `NeedSignin`-statusfejl hvis opsløsningen returnerer `0`
- `DeviceId`: Tilbyder `to_bytes()`, `to_base64()` (22-karakterers rute-nøgle), `is_new()` og `is_renewed()`
- `Uid` / `GuestUid`: Brugeridentitetswrapper-typer, hent `UInt64`-identifikation via `val()`
- `CookieError`: Konfigurationsvalideringsfejl, indeholder `BadDomain`, `BadName` og `message()`

### Kodning og konstanthjælpere

- `b64url_encode(data)` / `b64url_decode(str)`: Base64url-kodning og -afkodning uden padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Hjælfefunktioner til domænenormalisering og syntaksvalidering
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstanter for cookie-standardnavn, standardfornyelsessekunder, enhedsidentifikationens byteantal og gyldighedsperiodens øvre grænse
