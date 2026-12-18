# hix/cookie

Stāvokli neuzglabājošas ierīces sīkdatnes (noklusējuma nosaukums `i`) izdošanas, automātiskās atjaunošanas un asinhronās lietotāja identitātes iegūšanas starpprogrammatūra.

Katrs ierīces identifikators tiek kodēts no 16 baitu kriptogrāfiska nejaušā skaitļa un 3 baitu izdošanas dienu kā 26 simbolu base64url virkne. Pirmajā piekļuvē tiek automātiski izdota ilgstoša `HttpOnly` sīkdatne; pēc atjaunošanas intervāla sasniegšanas tā tiek automātiski ritināta, tajā pašā laikā atbalstot lietotāja sesijas ID nepieciešamības gadījumā veicamu slinko ielādi.

Ja nepieciešams, pamatojoties uz publisko sufiksu sarakstu, automātiski iegūt reģistrējamo domēnu eTLD+1, lai sīkdatnes varētu koplietot starp apakšdomēniem, izmantojiet [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Lietošanas piemērs

Importējiet failā `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurējiet starpprogrammatūru un RPC apstrādes funkcijā iegūstiet ierīces un lietotāja identitāti:

```moonbit
// Izveidojiet starpprogrammatūru ar lietotāja identitātes meklēšanas atgriezenisko saiti
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL nozīmē viesi, nulle atšķirīga vērtība — pieteikta lietotāja ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC apstrādes funkcijā iegūstiet pēc vajadzības (viņā un tajā pašā partijā rezultāti tiek automātiski kešoti)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Saskarnes apraksts

### Starpprogrammatūra un domēna politika

- `CookieI()`: izveido noklusējuma ierīces sīkdatnes starpprogrammatūru (nosaukums `"i"`, tikai pašreizējais domēns, noklusējuma atjaunošanas periods — 12 dienas)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: izveido un piesaista asinhronas lietotāja identitātes izšķiršanas atgriezenisko saiti; pēdējā papildus pieņem `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: konfigurē sīkdatnes nosaukumu, domēna politiku, `Secure` atribūtu un to, vai uzticēties `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: nosaka atjaunošanas intervālu un laika avotu
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: esošam eksemplāram nosaka vai aizstāj asinhrono lietotāja identitātes izšķiršanas funkciju
- `CookieI::wrap(next)`: īsteno `@srv.Layer`, ievietojot ierīces identifikatoru un meklēšanas atgriezenisko saiti pieprasījuma atribūtos un pēc vajadzības ierakstot `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: definē Host-Only, fiksēta domēna vai pielāgotas izšķiršanas `Domain` politiku

### Identitātes iegūšana un datu tipi

- `extract_device(ctx)`: iegūst pašreizējās partijas `DeviceId`; ja starpprogrammatūra nav piesaistīta, tiek īslaicīgi izveidots jauns identifikators
- `extract_guest_uid(ctx)`: izsauc konfigurēto meklēšanas atgriezenisko saiti, lai iegūtu `GuestUid` (nepieteikta lietotāja gadījumā — `0`), un koplieto partijas kešatmiņu ar `extract_uid`
- `extract_uid(ctx)`: Izvelk pieteiktu lietotāja `Uid`; ja rezultāts ir `0`, izraisīt `NeedSignin` statusa kļūdu
- `DeviceId`: Nodrošina `to_bytes()`, `to_base64()` (22 rakstzīmi garu maršrutēšanas atslēgu), `is_new()` un `is_renewed()`
- `Uid` / `GuestUid`: Lietotāja identitātes apvalka tipi; `UInt64` identifikatoru iegūst ar `val()`
- `CookieError`: Konfigurācijas validācijas kļūda, kas satur `BadDomain`, `BadName` un `message()`

### Kodēšanas un konstantu palīgfunkcijas

- `b64url_encode(data)` / `b64url_decode(str)`: Base64url kodēšana un atkodēšana bez pildījuma
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Domena normalizācijas un sintakses validācijas palīgfunkcijas
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstantes – noklusējuma sīkdatnes nosaukums, noklusējuma atjaunošanas ilgums sekundēs, ierīces identifikatora garums bajos un derīguma termiņa augšējā robeža
