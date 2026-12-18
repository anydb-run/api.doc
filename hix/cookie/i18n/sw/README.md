# hix/cookie

Ki-mwada cha kutolewa kwa Cookie ya kifaa isiyo na hali (jina la chaguo-maalum `i`), kujaza upya kiotomatiki na utoaji asinkroni wa utambulisho wa mtumiaji.

Kila kitambulisho cha kifaa kinachanganywa kama mfululizo wa herufu 26 za base64url kutoka baiti 16 za nasibu za kihisabati na baiti 3 za siku za kutolewa; mwagoro wa kwanza hutoa kiotomatiki `HttpOnly` Cookie yenye maisha marefu, baada ya kufikia muda wa kujaza upya inajaza upya kiorosho, na pia inasaidia kutolea kama inavyohitajika ID ya mkutano wa mtumiaji.

Ikiwa unahitaji kutolea kiotomatiki domaini inayoweza kurejisteriwa eTLD+1 kulingana na orodha ya suffix ya kawaida ili kushiriki Cookie kati ya kidomaini, tumia [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) pamoja nayo.

## Mfano wa Matumizi

Ingiza kwenye `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Weka mipangilio ya ki-mwada na utoe utambulisho wa kifaa na mtumiaji kwenye kazi ya kukabiliana na RPC:

```moonbit
// Jenga ki-mwada chenye callback ya kutafuta utambulisho wa mtumiaji
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Kurudi 0UL inamaanisha mgeni, isi-sifuri inamaanisha ID ya mtumiaji aliyeingia
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Toa kwenye kazi ya kukabiliana na RPC kama inavyohitajika (matokeo ndani ya kundi moja hufihirishwa kiotomatiki)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Maelezo ya Interface

### Ki-mwada na Mipango ya Domaini

- `CookieI()`: Jenga ki-mwada cha chaguo-maalum kwa Cookie ya kifaa (jina `"i"`, domaini ya sasa pekee, kujaza upya cha chaguo-maalum ni siku 12)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Jenga na uweke callback ya kutatua utambulisho wa mtumiaji kwa asinkroni, ile ya pili inapokea pia `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Weka jina la Cookie, mpango wa domaini, sifa ya `Secure` na ikiwa `X-Forwarded-Host` inaminika
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Weka muda wa kujaza upya na chanzo cha saa
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Weka au badilisha mtatua wa utambulisho wa mtumiaji wa asinkroni kwa mfano uliopo
- `CookieI::wrap(next)`: Tima `@srv.Layer`, ingiza kitambulisho cha kifaa na callback ya utafuta kwenye sifa za ombi na andika `Set-Cookie` kama inavyohitajika
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Taka mpango wa `Domain` ya Host-Only, domaini thabiti au uchambuzi wa mtumwa

### Utoaji wa Utambulisho na Aina za Data

- `extract_device(ctx)`: Toa `DeviceId` ya kundi la sasa, ikiwa ki-mwada hakijawekwa, toa kitambulisho kipya kiolesura
- `extract_guest_uid(ctx)`: Rudia callback ya utafuta iliyowekwa ili kutoa `GuestUid` (isiyo `0` ikiwa si mtumiaji aliyeingia), na kushirika kumbukumbu ya kundi na `extract_uid`
- `extract_uid(ctx)`: Toa `Uid` ya mtumiaji aliyeingia, ikiwa utafuta inarudi `0` kutuma kosa ya hali ya `NeedSignin`
- `DeviceId`: Inatoa `to_bytes()`, `to_base64()` (kitufe cha njia cha herufu 22), `is_new()` na `is_renewed()`
- `Uid` / `GuestUid`: Aina za kupakia utambulisho wa mtumiaji, pata kitambulisho cha `UInt64` kwa `val()`
- `CookieError`: Kosa la ukaguzi wa mipangilio, linajumuisha `BadDomain`, `BadName` na `message()`

### Mchanganyiko na Msaada wa Vidogo

- `b64url_encode(data)` / `b64url_decode(str)`: Uchanganishaji na uchanganishaji wa base64url bila kupakisha
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Kazi za kusahihisha domaini na ukaguzi wa sintaks
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Vidogo vya chaguo-maalum vya jina la Cookie, sekundu za kujaza upya za chaguo-maalum, idadi ya baiti za kitambulisho cha kifaa na hadhi ya juu ya muda wa matumizi
