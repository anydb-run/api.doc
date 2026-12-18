# hix/cookie

Olekuvaba seadme Cookie (vaikenimi `i`) väljastamise, automaatse uuendamise ja asünkroonse kasutaja identiteedi väljatoomise vahetarkvara.

Iga seadme identifikaator kodeeritakse 16 baiti krüptograafilise juhusliku arvu ja 3 baiti väljastamispäevade põhjal 26 märgi pikkuseks base64url-ahelaks; esimesel külastusel väljastatakse automaatselt pikaajaline `HttpOnly` Cookie, uuendamisperioodi möödudes uuendatakse seda automaatselt ning toetatakse ka kasutaja seansi ID vajaduspõhist laadimist.

Kui soovite avalike domäänilõppude loendi (PSL) põhjal automaatselt eraldada registreeritava domeeni eTLD+1, et jagada Cookie-d alamdomäänide vahel, kasutage koos [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Kasutusnäide

Impordi failis `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigureeri vahetarkvara ja too RPC-töötlusfunktsioonis välja seadme ning kasutaja identiteet:

```moonbit
// Looge vahetarkvara koos kasutaja identiteedi päringu tagasisidega
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL tagastamisel on tegu külastajaga, nullist erinev väärtus tähendab sisselogitud kasutaja ID-d
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Too RPC-töötlusfunktsioonis välja vajadusel (sama partii sees tulemused salvestatakse automaatselt vahemällu)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Liidese kirjeldus

### Vahetarkvara ja domeenipoliitika

- `CookieI()`: loob vaikeseadme Cookie vahetarkvara (nimi `"i"`, ainult praeguse domeeni jaoks, vaikimisi 12-päevane uuendamisperiood)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: loob ja kinnitab asünkroonse kasutaja identiteedi lahendamise tagasiside; viimane võtab lisaks vastu `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: konfigureerib Cookie nime, domeenipoliitikat, `Secure` atribuuti ning seda, kas usaldada `X-Forwarded-Host`-i
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: määrab uuendamisperioodi ja kellallika
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: määrab või asendab olemasoleva instantsi asünkroonse kasutaja identiteedi lahendaja
- `CookieI::wrap(next)`: rakendab `@srv.Layer`-i, süstitab seadme identifikaatori ja päringutagasiside päringu atribuutidesse ning kirjutab vajaduse korral `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: määratleb `Domain`-poliitika: ainult võõrustaja (Host-Only), fikseeritud domeen või kohandatud lahendamine

### Identiteedi väljatoomine ja andmetüübid

- `extract_device(ctx)`: toob välja käesoleva partii `DeviceId`; kui vahetarkvara pole kinnitatud, genereeritakse ajutiselt uus identifikaator
- `extract_guest_uid(ctx)`: kutsub konfigureeritud päringutagasisidet, et tuua välja `GuestUid` (sisselogimata korral `0`), ning jagab partii-sesest vahemälu `extract_uid`-iga
- `extract_uid(ctx)`: toob välja sisselogitud kasutaja `Uid`; kui päring tagastab `0`, visatakse `NeedSignin` olekuvea
- `DeviceId`: pakub meetodeid `to_bytes()`, `to_base64()` (22 märgi marsruudiavain), `is_new()` ja `is_renewed()`
- `Uid` / `GuestUid`: kasutaja identiteedi pakendustüübid, mille `val()` meetod tagastab `UInt64` identifikaatori
- `CookieError`: konfigureerimise kontrollvea, mis hõlmab `BadDomain`-i, `BadName`-i ja `message()`

### Kodeerimine ja abikonstandid

- `b64url_encode(data)` / `b64url_decode(str)`: täitmata base64url kodeerimine ja dekooderimine
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: domeeni normaliseerimise ja süntaksikontrolli abifunktsioonid
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie vaikimisi nimi, vaikimisi uuendamisperiood sekundites, seadme identifikaatori baitide arv ja kehtivusaja ülempiir – konstandid
