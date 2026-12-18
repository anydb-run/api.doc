# hix/cookie

Estatutugabeen gailu-Cookiea (izanen lehenetsia `i`) emititzea, berrizketa automatikoa eta erabiltzaile-identitatea asinkronoki ateratzeko middleware-a.

Gailu-identifikatzaile bakoitza 16 byteko zenbaki kriptografiko ausazko bat eta 3 byteko emititze-egunak 26 karaktereko base64url kate gisa kodetzen dira. Lehen sarbidean `HttpOnly` iraungapen luzeeko Cookiea automatikoki ematen da; berrizketa-tarteera iristean automatikoki berritzen da, eta beharrez gero erabiltzaile-sesio ID-a laster-kargatzen da.

Publiko-bisau zerrendan oinarrituta erregistratu daitekeen domeinua eTLD+1 automatikoki ateratzea eta azpitamenoen artean Cookieak partekatzeko, mesedez erabili [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Erabilera-adibidea

`moon.pkg`-n sartu:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfiguratu middleware-a eta RPC-kudeaketa-funtzioan gailu- eta erabiltzaile-identitatea atera:

```moonbit
// Erabiltzaile-identitate-bilaketa-erantzun-bideratuarekin middleware-a eraiki
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL kiroak bisitari adierazten du; zero ez balitz, erabiltzaile sartutako ID-a
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// RPC-kudeaketa-funtzioan behar duzunean atera (bereizketa berdinaren barruan emaitzak automatikoki cache-an gordetzen dira)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Interfazearen azaldura

### Middleware-a eta domeinuen politika

- `CookieI()`: gailu-Cookie lehenetsiko middleware-a eraiki (izanena `"i"`, oraingo domeinua baino ez, 12 egungo berrizketa lehenetsia)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: erabiltzaile-identitate-analisi asinkronoaren erantzun-bideratua eraiki eta gehitu; bigarrenek `@srv.Request` jaso ere egiten du
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Cookie-ren izena, domeinu-politika, `Secure` atributua eta `X-Forwarded-Host` fidatuta edo ez konfiguratu
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: berrizketa-tartea eta ordu-iturria ezarri
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: existitzeko instantziarako erabiltzaile-identitate-analisi asinkronoa ezarri edo ordeztu
- `CookieI::wrap(next)`: `@srv.Layer` exekutatu, gailu-identifikatzailea eta bilaketa-erantzun-bideratua eskaera-propietateetan sartu eta behar duzunean `Set-Cookie` idatzi
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, domeinu finko edo bereizketa pertsonalizatuaren `Domain` politika definitu

### Identitate-ateratzea eta datu-motak

- `extract_device(ctx)`: bereizketa uneko `DeviceId` atera; middleware-a ez badago, identifikatzaile berri temporea sortu
- `extract_guest_uid(ctx)`: konfiguratu gabeko bilaketa-erantzun-bideratua deitu `GuestUid` ateratzeko (sartu ez bada `0`), eta `extract_uid`-rekin bereizketa-barruko cache-a partekatu
- `extract_uid(ctx)`: sartu gabeko erabiltzailearen `Uid` atera; bilaketak `0` itzuliko balitz, `NeedSignin` egoera-errorea jasoko du
- `DeviceId`: `to_bytes()`, `to_base64()` (22 karaktereko bide-gakoa), `is_new()` eta `is_renewed()` eskaini
- `Uid` / `GuestUid`: erabiltzaile-identitatearen balizka mota, `val()` bidez `UInt64` identifikatzailea lortu
- `CookieError`: konfigurazio-begiztako erroreak, `BadDomain`, `BadName` eta `message()` barne

### Kodeketa eta konstante laguntzak

- `b64url_encode(data)` / `b64url_decode(str)`: beteta gabeko base64url kodeketa-deskodeketa
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: domeinuen normalizazio eta sintaxia-egiaztapen funtzio laguntzaileak
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Cookie izen lehenetsia, berrizketa segundu lehenetsia, gailu-identifikatzailearen byte kopurua eta iraungapen-mugaren konstanteak
