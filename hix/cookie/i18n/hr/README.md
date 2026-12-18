# hix/cookie

Posrednička komponenta za izdavanje Cookiea uređaja bez stanja (zadani naziv `i`), automatsko obnavljanje i asinkrono izdvajanje korisničkog identiteta.

Svaki identifikator uređaja kodira se iz 16 bajtova kriptografski nasumičnih podataka i 3 bajta dana izdavanja u 26-značajkani base64url niz; pri prvom posjetu automatski se izdaje `HttpOnly` Cookie s dugim vijekom trajanja, nakon dostizanja intervala obnavljanja automatski se kotrljano obnavlja, a istovremeno podržava se odloženo učitavanje ID-a korisničke sesije po potrebi.

Ako želite automatski izdvojiti registrabilni domen eTLD+1 na temelju javnog sufiksog popisa radi dijeljenja Cookiea među poddomenama, uparite s [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Primjer korištenja

U `moon.pkg` učitajte:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Podesite posredničku komponentu i izdvojite identitet uređaja te korisnika u obradnim funkcijama RPC poziva:

```moonbit
// Izgradite posredničku komponentu s povratnom funkcijom upita korisničkog identiteta
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Povratak 0UL označava gosta, a nenula vrijednost označava ID prijavljenog korisnika
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Izdvajanje po potrebi u RPC obradnoj funkciji (rezultati se automatski predmemoriraju unutar iste serije)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Opis sučelja

### Posrednička komponenta i politika domene

- `CookieI()`: Gradi posredničku komponentu zadanih Cookiea uređaja (naziv `"i"`, samo trenutna domena, zadano obnavljanje na 12 dana)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Gradi i privijeka asinkronu povratnu funkciju za razrješenje korisničkog identiteta, potonja dodatno prima `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Podesuje naziv Cookiea, politiku domene, atribut `Secure` te povjerenje u `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Postavlja interval obnavljanja i izvor sata
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Postavlja ili zamjenjuje asinkroni razrješivač korisničkog identiteta na postojećoj instanci
- `CookieI::wrap(next)`: Sprovede `@srv.Layer`, ubrizgava identifikator uređaja i povratnu funkciju upita u svojstva zahtjeva te po potrebi upisuje `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definira Host-Only, fiksnu domenu ili prilagođenu politiku razrješenja `Domain`

### Izdvajanje identiteta i vrste podataka

- `extract_device(ctx)`: Izdvaja `DeviceId` trenutne serije; ako posrednička komponenta nije montirana, privremeno generira novi identifikator
- `extract_guest_uid(ctx)`: Poziva podesenu povratnu funkciju upita za izdvajanje `GuestUid` (`0` za neprijavljenog) te dijeli predmemoriju serije s `extract_uid`
- `extract_uid(ctx)`: Izdvaja `Uid` prijavljenog korisnika; ako upit vrati `0`, baca pogrešku stanja `NeedSignin`
- `DeviceId`: Pruža `to_bytes()`, `to_base64()` (22-značajkani ključ za usmjeravanje), `is_new()` i `is_renewed()`
- `Uid` / `GuestUid`: Omotne vrste korisničkog identiteta; `UInt64` identifikator dobiva se putem `val()`
- `CookieError`: Pogreška provjere konfiguracije; uključuje `BadDomain`, `BadName` i `message()`

### Pomoćne funkcije za kodiranje i konstante

- `b64url_encode(data)` / `b64url_decode(str)`: Kodiranje i dekodiranje base64url bez popunjavanja
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Pomoćne funkcije za normalizaciju domene i provjeru sintakse
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstante za zadani naziv Cookiea, zadani broj sekundi obnavljanja, broj bajtova identifikatora uređaja i gornju granicu vijeka trajanja
