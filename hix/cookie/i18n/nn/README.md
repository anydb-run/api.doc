# hix/cookie

Mellomvara for utsending av statelause enhets-Cookies (standardnamn `i`), automatisk fornying og asynkron uttrekking av brukaridentitet.

Kvar enhetsidentifikator kodast frå 16 byte kryptografisk tilfelle og 3 byte for utgangsdagar som ein 26 teikn lang base64url-streng. Ved første besøk vert ein `HttpOnly`-Cookie med lang levetid send automatisk, og når fornyingsintervallet er oppnådd, blir Cookie-n rullande fornya automatisk. Støttar òg treig lasting av brukarsesjons-ID etter behov.

For automatisk uttrekking av registrerbart domene (eTLD+1) basert på den offentlege suffikslista, slik at Cookie kan delast over underdomener, kombiner med [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Brukseksempel

Importer i `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Set opp mellomvara og uttrekk enhet og brukaridentitet i RPC-handlingar:

```moonbit
// Bygg opp mellomvara med ein asynkron brukaridentitetsoppslagskaltilbake
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Returnerer 0UL for gjest, null for innlogga brukar-ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Uttrekk i RPC-handlinga etter behov (resultat i same batch blir automatisk buffert)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Grensesnittsskildring

### Mellomvara og domene-strategi

- `CookieI()`: Bygg standard enhets-Cookie-mellomvara (namn `"i"`, berre gjeldande domene, standard fornying på 12 dagar)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Bygg og heng ein asynkron brukaridentitetsløysar-kaltbake; den sistnemnde mottar òg `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Setje Cookie-namn, domene-strategi, `Secure`-eigenskap og om `X-Forwarded-Host` skal tillitast
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Setje fornyingsintervall og klokkekjelde
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Setje eller erstatte asynkron brukaridentitetsløyysnar for eksisterande instansar
- `CookieI::wrap(next)`: Implementerer `@srv.Layer`, injiserer identifikator og spørselskallbake i request-eigenskapar og skriv `Set-Cookie` etter behov
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definere Host-Only, fast domene eller eige parsings-`Domain`-strategi

### Identitetsuttrek og datatypar

- `extract_device(ctx)`: Hente `DeviceId` for gjeldande batch, generere midlertidig ny identifikator om mellomvara ikkje er montert
- `extract_guest_uid(ctx)`: Kalle konfigurert spørselskallbake for å hente `GuestUid` (`0` om ikkje innlogga), deler buffer innanfor batch med `extract_uid`
- `extract_uid(ctx)`: Hente `Uid` for innlogga brukar, kastar `NeedSignin`-tilstandssfeil om spørringa gir `0`
- `DeviceId`: Gjev `to_bytes()`, `to_base64()` (22 teikn routing-nøkkel), `is_new()` og `is_renewed()`
- `Uid` / `GuestUid`: Brukaridentitetswrapper-typer, hente `UInt64`-identifikator via `val()`
- `CookieError`: Konfigurasjonsvalideringsfeil, inneheld `BadDomain`, `BadName` og `message()`

### Koding og konstanthjelpar

- `b64url_encode(data)` / `b64url_decode(str)`: Base64url-koding/avkoding utan padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Domene-normalisering og syntaksvalidering hjelpfunksjonar
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Standardnamn på cookie, standardtal på sekund før fornying, tal på byte i eining-ID og øvre grense for gyldigheitstid – konstantar
