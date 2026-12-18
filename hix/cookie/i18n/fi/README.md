# hix/cookie

Välitin laitteiden cookieiden (oletusnimi `i`) myöntämiseen, automaattiseen uudistamiseen ja asynkroniseen käyttäjätunnusidentifikaation poimintaan.

Jokainen laitetunniste koostuu 16 tavun kryptografisesta satunnaislukusta ja 3 tavun myöntämispäivämäärästä, jotka koodataan 26 merkin base64url-merkkijonoksi. Ensimmäisellä käynnillä myönnetään automaattisesti `HttpOnly`-cookie, ja kun uudistamisväli täyttyy, se pyöritetään automaattisesti uudelleen. Samalla tuetaan käyttäjän istunto-ID:n lasko lataus tarpeen mukaan.

Jos haluat poimia rekisteröitävän verkkotunnuksen (eTLD+1) automaattisesti julkisen päätteelisteen perusteella ja jakaa cookiet alidomainien välillä, käytä yhdessä [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl)。

## Käyttötapa

Tuo `moon.pkg`-tiedostoon:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfiguroi välitysohjelma ja poimi laite- sekä käyttäjätunnus RPC-käsittelyfunktiosta：

```moonbit
// Rakenna välitysohjelma käyttäjätunnuksen haku-palautuskutsulla
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Palauta 0UL vierailijalle; nollasta poikkeava arvo tarkoittaa kirjautuneen käyttäjän ID:tä
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Poimi tarvittaessa RPC-käsittelyfunktiosta (tulokset välimuistitetaan automaattisesti samassa erässä)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Rajapinnan kuvaus

### Välitysohjelma ja verkkotunnusstrategiat

- `CookieI()`：Luo oletusarvoinen laitteen cookie-välitysohjelma (nimi `"i"`, vain nykyinen verkkotunnus, oletusarvoinen 12 päivän uusimisaika)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`：Luo ja liitä asynkroninen käyttäjätunnuksen tarkistus-palautuskutsu; jälkimmäinen ottaa lisäksi vastaan `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`：Määritä cookien nimi, verkkotunnusstrategia, `Secure`-ominaisuus sekä luotetaanko `X-Forwarded-Host`-otsake
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`：Aseta uusimisväli ja kellonlähde
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`：Aseta tai korvaa olemassa olevaan instanssiin asynkroninen käyttäjätunnuksen tarkistaja
- `CookieI::wrap(next)`：Toteuta `@srv.Layer`, syötä laitetunnus ja haku-palautuskutsu pyynnön ominaisuuksiin sekä kirjoita tarvittaessa `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`：Määritä Host-Only-, kiinteän verkkotunnuksen tai mukautetun tarkistuksen `Domain`-strategia

### Tunnusten poiminta ja tietotyypit

- `extract_device(ctx)`：Poimi nykyisen erän `DeviceId`; jos välitysohjelmaa ei ole liitetty, luodaan väliaikaisesti uusi tunniste
- `extract_guest_uid(ctx)`：Kutsu konfiguroitua haku-palautuskutsua poimimaan `GuestUid` (kirjautumattomalle arvo `0`) ja jaa samaa eräkohtaista välimuistia `extract_uid` kanssa
- `extract_uid(ctx)`：Poimi kirjautuneen käyttäjän `Uid`; jos haku palauttaa arvon `0`, heitetään `NeedSignin`-tilavirhe
- `DeviceId`：Tarjoaa metodit `to_bytes()`, `to_base64()` (22 merkin reititysavain), `is_new()` ja `is_renewed()`
- `Uid` / `GuestUid`：Käyttäjätunnuksen pakkaustyypit, joiden `val()`-metodi palauttaa `UInt64`-tunnisteen
- `CookieError`：Konfiguraation tarkistusvirhe, johon kuuluvat `BadDomain`, `BadName` ja `message()`

### Koodaus- ja vakioavustukset

- `b64url_encode(data)` / `b64url_decode(str)`：Täydennysmerkitön base64url-koodaus ja -dekoodaus
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`：Verkkotunnuksen normalisointiin ja syntaksintarkistukseen tarkoitetut apufunktiot
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`：Cookien oletusnimi, oletusarvoinen uusimisaika sekunteina, laitteen tunnisteen byttemäärä ja voimassaoloajan enimmäisarvo
