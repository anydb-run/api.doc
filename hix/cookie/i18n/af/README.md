# hix/cookie

Middleware vir die uitreiking, outomatiese verlenging en asynchrone onttrekking van gebruikersidentiteit vir toestandslose toestelle se koekies (standaardnaam `i`).

Elke toestelidentifiseerder word gekodeer as ’n 26-karakter base64url-string uit ’n kriptografies ewekansige 16-baiteenheid en ’n 3-baiteenheid-kodering van die uitreikingsdae; tydens die eerste besoek word ’n langwerkende `HttpOnly`-koekie outomaties uitgereik en outomaties vernuwe sodra die verlengingsinterval bereik word, met ondersteuning vir versoeke gebaseerde traaglaai van die gebruikerssessie-ID.

Indien u die openbare sufikslys wil gebruik om registreerbare domeine eTLD+1 outomaties te onttrek en koekies oor subdomeine heen te deel, kombineer dit asseblief met [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Gebruiksvoorbeeld

Voer dit in `moon.pkg` in:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigureer die middleware en onttrek die toestel- en gebruikersidentiteit binne die RPC-verwerkingsfunksie:

```moonbit
// Skep middleware met ’n terugroeifunksie vir gebruikersidentiteitsnavrae
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // ’n Terugwaarde van 0UL dui ’n besoeker aan; ’n nie-nulwaarde dui die ID van ’n aangemeldde gebruiker aan
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Onttrek dit na behoefte binne die RPC-verwerkingsfunksie (resultate word outomaties binne dieselfde bondel gebuffer)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Oorsig van die koppelvlak

### Middleware en domeinbeleid

- `CookieI()`: Skep die standaard-toestelkoekiemiddleware (naam `"i"`, slegs vir die huidige domein, met ’n standaardverlenging van 12 dae)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Skep en koppel ’n asynchrone terugroeifunksie vir gebruikersidentiteitsontleding; laasgenoemde ontvang boonop `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfigureer die koekienaam, domeinbeleid, `Secure`-eienskap en of `X-Forwarded-Host` vertrou moet word
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Stel die verlengingsinterval en klokbron in
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Stel of vervang die asynchrone gebruikersidentiteitsontleder vir ’n bestaande instansie
- `CookieI::wrap(next)`: Implementeer `@srv.Layer` deur die toestelidentifiseerder en navraagterugroeifunksie aan die versoekeienskappe toe te voeg en, waar nodig, `Set-Cookie` te skryf
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definieer onderskeidelik Host-Only-, vaste-domein- of pasgemaakte ontledingsbeleid vir `Domain`

### Identiteitsonttrekking en datatipes

- `extract_device(ctx)`: Onttrek die `DeviceId` van die huidige bondel; indien geen middleware gekoppel is nie, word ’n nuwe identifiseerder tydelik gegenereer
- `extract_guest_uid(ctx)`: Roep die gekonfigureerde navraagterugroeifunksie aan om `GuestUid` te onttrek (`0` indien nie aangemeld nie) en deel die bondelgebaseerde buffer met `extract_uid`
- `extract_uid(ctx)`: Onttrek die `Uid` van die aangemeldde gebruiker; indien die navraag `0` teruggee, word die `NeedSignin`-statusfout gegenereer
- `DeviceId`: Verskaf `to_bytes()`, `to_base64()` (’n 22-karakterroetsleutel), `is_new()` en `is_renewed()`
- `Uid` / `GuestUid`: Verpakkings tipes vir gebruikersidentiteit; verkry die `UInt64`-identifiseerder met `val()`
- `CookieError`: Konfigurasie- en valideringsfoute, insluitend `BadDomain`, `BadName` en `message()`

### Kodering en konstantehulpmiddels

- `b64url_encode(data)` / `b64url_decode(str)`: Kodering en dekodering van base64url sonder opvulling
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Hulpmiddelfunksies vir domeinnormalisering en sintaktiese validasie
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstantes vir die standaardkoekienaam, standaardverlengingstyd in sekondes, die aantal baites in ’n toestelidentifiseerder en die maksimum geldigheidsduur
