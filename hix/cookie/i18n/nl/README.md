# hix/cookie

Tussenlaag voor het uitgeven van stateless device-cookies (standaardnaam `i`), automatische vernieuwing en asynchrone extractie van gebruikersidentiteit.

Elk apparaat-ID wordt gecodeerd als een base64url-reeks van 26 tekens uit 16 byte cryptografisch willekeurige data en 3 byte uitgifte-dagen. Bij het eerste bezoek wordt automatisch een langlopend `HttpOnly`-cookie uitgegeven; nadat het vernieuwingsinterval is bereikt, wordt dit automatisch gerolde-vernieuwd. Tegelijkertijd wordt er ondersteuning geboden voor het op aanvraag lazy laden van de gebruikerssessie-ID.

Voor het automatisch extraheren van het registrerbare domein eTLD+1 op basis van de Publieke Suffix Lijst met het oog op cross-subdomein-gegevensdeling van cookies, gebruik in combinatie met [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Gebruiksvoorbeeld

Importeer in `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configureer de tussenlaag en extraher apparaat- en gebruikersidentiteit in de RPC-verwerkingssfunctie:

```moonbit
// Tussenlaag bouwen met gebruikersidentiteitsopvragingscallback
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Terugkeer 0UL = gast, niet-nul = ingelogde gebruikers-ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Op aanvraag extraheren in de RPC-verwerkingssfunctie (resultaten worden automatisch gecachte binnen dezelfde batch)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Interface-omschrijving

### Tussenlaag en domeinbeleid

- `CookieI()`: construeert de standaard device-cookie-tussenlaag (naam `"i"`, alleen huidig domein, standaard 12 dagen vernieuwing)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: construeert en monteert de asynchrone gebruikersidentiteitsopvragingscallback, de laatste ontvangt aanvullend `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: configureert cookie-naam, domeinbeleid, `Secure`-eigenschap en of `X-Forwarded-Host` wordt vertrouwd
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: stelt het vernieuwingsinterval en de klokbron in
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: stelt voor een bestaand exemplaar de asynchrone gebruikersidentiteitsopvraagger in of vervangt deze
- `CookieI::wrap(next)`: implementeert `@srv.Layer`, injecteert apparaat-ID en opvragingscallback in de request-eigenschappen en schrijft op aanvraag `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: definieert een Host-Only, vast domein of custom-parsende `Domain`-beleid

### Identiteitsextractie en datatypen

- `extract_device(ctx)`: extrahert het `DeviceId` van de huidige batch; wordt tijdelijk een nieuw identificeernummer gegenereerd als de tussenlaag niet is gemonteerd
- `extract_guest_uid(ctx)`: roept de geconfigureerde opvragingscallback aan om `GuestUid` te extraheren (`0` bij niet ingelogd) en deelt de batch-cache met `extract_uid`
- `extract_uid(ctx)`: extrahert het `Uid` van de ingelogde gebruiker; gooit een `NeedSignin`-state-fout als de opvraag `0` teruggeeft
- `DeviceId`: biedt `to_bytes()`, `to_base64()` (22-tekens routetref), `is_new()` en `is_renewed()`
- `Uid` / `GuestUid`: verpakkingsstypen voor gebruikersidentiteit, gebruik `val()` om de `UInt64`-identificatie te verkrijgen
- `CookieError`: configuratieverificatiefout, bevat `BadDomain`, `BadName` en `message()`

### Codering en constante hulpen

- `b64url_encode(data)` / `b64url_decode(str)`: base64url-codering en -decodering zonder padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: hulpfuncties voor domeinnormalisatie en syntaxisverificatie
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: constanten voor de standaard cookie-naam, standaard vernieuwingsseconden, apparaat-ID bytecount en maximale geldigheidsduur
