# hix/cookie

Middleware pentru emiterea, reînnoirea automată și extracția asincronă a identității utilizatorului pentru Cookie-uri de dispozitiv fără stare (nume implicit `i`).

Fiecare identificator de dispozitiv este codificat ca șir base64url de 26 de caractere, format din 16 octeți de aleatoriu criptografic și 3 octeți de zile de emitere. La prima vizită se emite automat un Cookie de lungă durată `HttpOnly`; odată atins intervalul de reînnoire, acesta se reînnoirește automat în mod iterativ, cu suport pentru încărcare lentă la cerere a ID-ului de sesiune al utilizatorului.

Pentru extragerea automată a domeniului înregistrabil eTLD+1 pe baza Listei de sufixe publice, cu partajarea Cookie-urilor între subdomenii, utilizați în pereche cu [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Exemplu de utilizare

Introduceți în `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Configurați middleware-ul și extrageți identitatea dispozitivului și a utilizatorului în funcția de gestionare RPC:

```moonbit
// Construiește middleware-ul cu callback de interogare a identității utilizatorului
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Returnează 0UL pentru oaspeți, valoare non-zero pentru ID-ul utilizatorului autentificat
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Extragere la cerere în funcția de gestionare RPC (rezultatele sunt stocate automat în cache în cadrul aceleiași partii)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Descrierea interfeței

### Middleware și politici de domeniu

- `CookieI()`: construiește middleware-ul implicit de Cookie pentru dispozitive (nume `"i"`, doar domeniul curent, reînnoire implicită la 12 zile)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: construiește și atașează callback-ul asincron de rezolvare a identității utilizatorului; varianta `uid_head` primește suplimentar un `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: configurează numele Cookie-ului, politica de domeniu, atributul `Secure` și dacă se acordă încredere în `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: setează intervalul de reînnoire și sursa de ceas
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: setează sau înlocuiește rezolvatorul asincron de identitate a utilizatorului pentru o instanță existentă
- `CookieI::wrap(next)`: implementează `@srv.Layer`, injectând identificatorul dispozitivului și callback-ul de interogare în atributele cererii și scriind în `Set-Cookie` la cerere
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: definesc politici de `Domain` de tip Host-Only, domeniu fix sau analiză personalizată

### Extracția identității și tipuri de date

- `extract_device(ctx)`: extrage `DeviceId` din partida curentă; dacă middleware-ul nu este atașat, generează provizoriu un identificator nou
- `extract_guest_uid(ctx)`: apelează callback-ul de interogare configurat pentru a extrage `GuestUid` (`0` pentru utilizatori neautentificați), partajând cache-ul din partidă cu `extract_uid`
- `extract_uid(ctx)`: extrage `Uid` pentru utilizatorul autentificat; dacă interogarea returnează `0`, aruncă o eroare de stare `NeedSignin`
- `DeviceId`: oferă `to_bytes()`, `to_base64()` (cheie de rutare de 22 de caractere), `is_new()` și `is_renewed()`
- `Uid` / `GuestUid`: tipuri de învăluare pentru identitatea utilizatorului; identificatorul `UInt64` se obține prin `val()`
- `CookieError`: eroare de validare a configurației, care conține `BadDomain`, `BadName` și `message()`

### Codare și constante auxiliare

- `b64url_encode(data)` / `b64url_decode(str)`: codare/decodare base64url fără padding
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: funcții auxiliare de normalizare a domeniului și validare sintactică
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: numele implicit al Cookie-ului, secunde implicite de reînnoire, lungimea identificatorului de dispozitiv în octeți și limita maximă a termenului de valabilitate
