# hix/cookie

Middleware for utstedelse, automatisk fornying og asynkron uttrekk av brukeridentitet for tilstandslose enhet-Cookies (standardnavn `i`).

Hver enhetsidentitet er en 26 tegn lang base64url-streng som koder 16 byte kryptografisk tilfellsverdi og 3 byte dager siden utstedelse. Ved første besøk utstedes automatisk en langlevende `HttpOnly`-cookie. Når fornyingsintervallet er nådd, rulleres fornyingen automatisk, og brukersesjons-IDer late-lastes etter behov.

For automatisk uttrekk av registrerbart domene (eTLD+1) basert på offentlig suffiksliste for cookie-delning mellom underdomener, bruk [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurer middleware og uttrekk enhets- og brukeridentitet i RPC-behandlingsfunksjoner:

```moonbit
// Opprett middleware med callback for brukeroppslag
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Returnerer 0UL for gjest, ikke-null for id til innlogget bruker
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Ut trekker etter behov i RPC-behandlingsfunksjoner (resultat i samme batch er automatisk cachet)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Grensesnittbeskrivelse

### Middleware og domanepolitikk

- `CookieI()`: Oppretter standard enhet-Cookie-middleware (navn `"i"`, kun gjeldende domene, standard 12 dagers fornying)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Oppretter og monterer asynkron callback for brukergjenkjenning; den siste mottar i tillegg `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfigurerer Cookie-navn, domanepolitikk, `Secure`-egenskap og om `X-Forwarded-Host` skal tillites
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Setter fornyingsintervall og klokkekilde
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Sett eller erstatt asynkron brukeridentitetsparser for en eksisterende instans
- `CookieI::wrap(next)`: Implementerer `@srv.Layer`, injiserer enhetsidentifikator og spørringskaltilbake i forespørselsegenskapene og skriver til `Set-Cookie` ved behov
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definerer `Domain`-strategier for Host-Only, fast domene eller tilpasset oppslag

### Identitetsuttrekking og datatyper

- `extract_device(ctx)`: Henter `DeviceId` for gjeldende kull; hvis mellomvaren ikke er montert, genereres en ny identifikator midlertidig
- `extract_guest_uid(ctx)`: Kaller den konfigurerte spørringskaltilbake for å hente `GuestUid` (0 hvis ikke logget inn) og deler kullcachen med `extract_uid`
- `extract_uid(ctx)`: Henter `Uid` for en innlogget bruker; hvis spørringen returnerer 0, kastes en `NeedSignin`-tilstandsfeil
- `DeviceId`: Tilbyr `to_bytes()`, `to_base64()` (22 tegn rutenøkkel), `is_new()` og `is_renewed()`
- `Uid` / `GuestUid`: Innpakningstyper for brukeridentitet; henter `UInt64`-identifikator via `val()`
- `CookieError`: Feil ved konfigurasjonsvalidering, inkluderer `BadDomain`, `BadName` og `message()`

### Hjelp til koding og konstanter

- `b64url_encode(data)` / `b64url_decode(str)`: Base64url-koding og -dekoding uten utfylling
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Hjelpfunksjoner for normalisering og syntaksvalidering av domenenavn
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstanter for standard cookie-navn, standard fornyelsestid i sekunder, antall byte i enhetsidentifikator og maksimal gyldighetstid
