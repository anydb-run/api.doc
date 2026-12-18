# hix/cookie

Mezprogramaro por eldonado de senŝtataj kukioj de aparatoj (defaŭlta nomo `i`), aŭtomata renovigo kaj asincrona eltiro de uzantidenteco.

Ĉiu aparata identigilo estas 26-signa base64url-ĉeno, kodita el 16 baitoj da kriptografia hazardeco kaj 3 baitoj de tagoj ekde eldonado. Ĉe la unua aliro aŭtomate eldoniĝas longa-dauŭra `HttpOnly`-kukio; atinginte la renovigan intervalon, ĝi aŭtomate ruliĝe renoviĝas, kaj samtempe subtenas laŭbezonan malluman ŝarĝadon de la seanca identigilo de la uzanto.

Se vi bezonas aŭtomate eltiri la registreblan domajnon eTLD+1 surbaze de publika sufiksa listo por kundividi kukion trans subdomajnoj, aldonu [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Ekzemploj de uzo

Alportu en `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Agordu la mezprogramaron kaj eltiru la aparatajn kaj uzantajn identecojn en la RPC-traktada funkcio:

```moonbit
// Konstruu mezprogramaron kun retrovokilo por serĉo de uzantidenteco
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL signifas vizitanton; nenula valoro signifas la ID-n de ensalutinta uzanto
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Eltiru laŭbezone en la RPC-traktada funkcio (rezultoj estas aŭtomate buferitaj ene de sama parto)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Priskribo de la interfaco

### Mezprogramaro kaj domajna strategio

- `CookieI()`: Konstruu la defaŭltan mezprogramaron por aparataj kukioj (nomo `"i"`, nur la nuna domajno, defaŭlta renovigo post 12 tagoj)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Konstruu kaj montu asincronan retrovokilon por analizo de uzantidenteco; la lasta ankaŭ ricevas `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Agordu la kukian nomon, la domajnan strategion, la atributon `Secure` kaj ĉu fidi `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Agordu la renovigan intervalon kaj la fonton de la horloĝo
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Agordu aŭ anstataŭigu la asincronan uzantidentec-analizilon por ekzistanta instanco
- `CookieI::wrap(next)`: Realigu `@srv.Layer`, injektu la aparatan identigilon kaj la serĉan retrovokilon en la petajn atributojn kaj laŭbezone skribu `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Difinu la strategion de `Domain` per Host-Only, fiksa domajno aŭ ĝenerala analizo

### Eltiro de identeco kaj datumtipoj

- `extract_device(ctx)`: Eltiru la `DeviceId` de la nuna parto; se la mezprogramaro ne estas montita, provizore generu novan identigilon
- `extract_guest_uid(ctx)`: Voku la agorditan serĉan retrovokilon por eltiri `GuestUid` (`0` se ne ensalutinta), kaj dividu la partan buferon kun `extract_uid`
- `extract_uid(ctx)`: Eltiru la `Uid` de ensalutinta uzanto; se la serĉo redonas `0`, ĵetu la statan eraron `NeedSignin`
- `DeviceId`: Disponigas `to_bytes()`, `to_base64()` (22-signa rota ŝlosilo), `is_new()` kaj `is_renewed()`
- `Uid` / `GuestUid`: Envolva tipo por uzantidenteco; per `val()` ricevu la `UInt64`-identigilon
- `CookieError`: Eraro pri agorda kontrolo, enhavanta `BadDomain`, `BadName` kaj `message()`

### Kodado kaj konstantaj helpiloj

- `b64url_encode(data)` / `b64url_decode(str)`: Kodado kaj malkodado per base64url sen plenigo
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Helpaj funkcioj por normaligo kaj sintaksa kontrolo de domajnoj
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstantoj por la defaŭlta kukia nomo, la defaŭlta renoviga tempo en sekundoj, la longo de la aparata identigilo en baitoj kaj la maksimuma valideca tempo en sekundoj
