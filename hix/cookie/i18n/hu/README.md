# hix/cookie

Állapotmentes eszköz-Cookie-kiállító (alapértelmezett név: `i`), automatikus meghosszabbítást és aszinkron felhasználói azonosító-kiolvasást támogató middleware.

Minden eszközazonosító 16 bájtos kriptográfiai véletlenszám és 3 bájtos kiállítási napok kódolásából álló, 26 karakteres base64url-karakterlánc. Első hozzáféréskor automatikusan kiállításra kerül egy `HttpOnly` hosszú életű Cookie; a megújítási időköz elérésekor az azonosító automatikusan megújul, emellett a felhasználói munkamenet-azonosító szükség szerinti lusta betöltése is támogatott.

Ha a nyilvános szuffixlista alapján automatikusan ki szeretné nyerni a regisztrálható domént (eTLD+1), hogy a Cookie több aldomain között is megosztható legyen, használja a [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl) csomagot.

## Használati példa

Importálás a `moon.pkg` fájlban:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

A middleware konfigurálása, valamint az eszköz- és felhasználói azonosító lekérése az RPC-feldolgozó függvényben:

```moonbit
// Middleware létrehozása felhasználói azonosító lekérdezési callback-függvénnyel
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // 0UL visszatérési érték látogatót, nem nulla érték bejelentkezett felhasználó azonosítóját jelzi
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Szükség szerinti lekérés az RPC-feldolgozó függvényben (az eredményeket az azonos adagon belül automatikusan gyorsítótárazza)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Felületi leírás

### Middleware és doménstratégia

- `CookieI()`: alapértelmezett eszköz-Cookie-middleware létrehozása (név: `"i"`, csak a jelenlegi doménre, alapértelmezett 12 napos megújítási idővel)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: aszinkronos felhasználói azonosító-feloldási callback létrehozása és csatolása; az utóbbi emellett `@srv.Request` paramétert is fogad
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: a Cookie neve, doménstratégiája, `Secure` attribútuma, valamint az `X-Forwarded-Host` megbízhatóságának beállítása
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: a megújítási időköz és az időforrás beállítása
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: aszinkronos felhasználói azonosító-feloldó beállítása vagy lecserélése egy már létező példányon
- `CookieI::wrap(next)`: `@srv.Layer` megvalósítása, amely beinjektálja az eszközazonosítót és a lekérdezési callback-függvényt a kérés tulajdonságaiba, majd szükség szerint beállítja a `Set-Cookie` fejlécet
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Host-Only, rögzített domén vagy egyéni feloldást alkalmazó `Domain`-stratégia meghatározása

### Azonosítók lekérése és adattípusok

- `extract_device(ctx)`: lekéri a jelenlegi adag `DeviceId` értékét; ha a middleware nincs csatolva, ideiglenesen új eszközazonosítót generál
- `extract_guest_uid(ctx)`: meghívja a konfigurált lekérdezési callback-függvényt a `GuestUid` lekéréséhez (bejelentkezés nélkül `0`), és az eredményt megosztja az `extract_uid` gyorsítótárával az azonos adagon belül
- `extract_uid(ctx)`: lekéri a bejelentkezett felhasználó `Uid` értékét; ha a lekérdezés `0` értéket ad vissza, `NeedSignin` állapothibát dob
- `DeviceId`: biztosít `to_bytes()`, `to_base64()` (22 karakteres útvonalkulcs), `is_new()` és `is_renewed()` módszereket
- `Uid` / `GuestUid`: felhasználói azonosító-csomagoló típusok, amelyek `val()` segítségével hozzáférhetővé teszik a `UInt64` azonosítót
- `CookieError`: konfiguráció-érvényesítési hiba, amely `BadDomain`, `BadName` és `message()` tagokat tartalmaz

### Kódolás és segédállandók

- `b64url_encode(data)` / `b64url_decode(str)`: töltés nélküli base64url-kódolás és -dekódolás
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: doménnév normalizálásához és szintaktikai érvényességének ellenőrzéséhez szolgáló segédfüggvények
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: a Cookie alapértelmezett neve, az alapértelmezett megújítási idő másodpercben, az eszközazonosító bájtszáma és az érvényességi idő felső határának állandói
