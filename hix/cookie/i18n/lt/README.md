# hix/cookie

Be būsenos įrenginio „Cookie" (numedžiavimas: `i`) išdavimo, automatinio atnaujinimo ir asinchroninio naudotojo tapatybės išvedimo tarpinis įsklandymas.

Kiekvienas įrenginio identifikatorius koduojamas iš 16 baitų kriptografinio atsitiktinio skaičiaus ir 3 baitų išdavimo dienų skaičiaus į 26 simbolių base64url eilutę; pirmojo apsilankymo metu automatiškai išduodamas ilgalaidis `HttpOnly` „Cookie", pasiekus atnaujinimo intervalą jis automatiškai besąlygiškai atnaujinamas, tuo pat metu palaikomas vėlavas naudotojo sesijos ID įkėlimas pagal poreikį.

Jei reikia pagal bendrąjį sufiksų sąrašą automatiškai išvesti registruojamą domeną (eTLD+1), kad „Cookie" būtų bendrinamas tarp požemenų, derinkite su [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Naudos pavyzdžiai

Įtraukite į `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Nustatykite tarpinį įsklandymą ir išveskite įrenginio bei naudotojo tapatybę RPC apdorojimo funkcijoje:

```moonbit
// Sukūkite tarpinį įsklandymą su naudotojo tapatybės užklausos grįžtamąja funkcija
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Grąžinus 0UL – lankytojas, nelaimas – prisijungusio naudotojo ID
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC apdorojimo funkcijoje išveskite pagal poreikį (to paties paketo rezultatai automatiškai kešinuojami)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Sąsajos aprašymas

### Tarpinis įsklandymas ir domenos politika

- `CookieI()`: sukuria numedžiavąjį įrenginio „Cookie" tarpinį įsklandymą (pavadinimas `"i"`, tik dabartinis domenas, numedžiavimas – 12 dienų atnaujinimas)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: sukuria ir prijungia asinchroninę naudotojo tapatybės išaiškintojo grįžtamąją funkciją, antroji papildomai priima `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: nustato „Cookie" pavadinimą, domenos politiką, `Secure` atributą ir ar pasitikima `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: nustato atnaujinimo intervalą ir laiko šaltinį
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: nustato arba pakeičia asinchroninį naudotojo tapatybės išaiškintuvą esamam egzempliui
- `CookieI::wrap(next)`: įgyvendina `@srv.Layer`, įdėlio identifikatorių ir užklausos grįžtamąją funkciją į užklausos savybes ir pagal poreikį įrašo `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: apibrėžia Host-Only, fiksuoto domeno arba custom išaiškintojo `Domain` politiką

### Tapatybės išvedimas ir duomenų tipai

- `extract_device(ctx)`: išvedžia dabartinio paketo `DeviceId`; jei tarpinis įsklandymas nėra prijungtas, laikinai sukuriamas naujas identifikatorius
- `extract_guest_uid(ctx)`: sukviečia nustatytą užklausos grįžtamąją funkciją, kad išvestų `GuestUid` (neprisijungęs – `0`), ir dalijasi paketo kešu su `extract_uid`
- `extract_uid(ctx)`: išvedžia prisijungusio naudotojo `Uid`; jei užklausa grąžina `0`, iškeliamas `NeedSignin` būsena klaida
- `DeviceId`: pateikia `to_bytes()`, `to_base64()` (22 simbolių maršrutavimo raktas), `is_new()` ir `is_renewed()`
- `Uid` / `GuestUid`: naudotojo tapatybės apvalkaliniai tipai, per `val()` gaunamas `UInt64` identifikatorius
- `CookieError`: nustatymų patikrinimo klaida, apima `BadDomain`, `BadName` ir `message()`

### Kodavimas ir konstantų pagalbinės priemonės

- `b64url_encode(data)` / `b64url_decode(str)`: be papildymo base64url kodavimas ir iškodavimas
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: domenos normalizavimo ir sintaksės patikrinimo pagalbinės funkcijos
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: „Cookie" numedžiavimas pavadinimas, numedžiavimas atnaujinimo sekundžių skaičius, įrenginio identifikatoriaus baitų skaičius ir galiojimo laikotarpio viršutinė riba konstantos
