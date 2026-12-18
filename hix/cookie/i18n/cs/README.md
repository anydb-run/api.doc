# hix/cookie

Middleware pro vydávání cookies (výchozí název `i`) pro bezstavy zařízení, jejich automatické obnovování a asynchronní extrahování identity uživatele.

Identifikátor každého zařízení je tvořen 16bajtovým kryptograficky náhodným číslem a 3bajtovým kódem dnů od vydání, zakódovaným jako 26znakový řetězec base64url. Při první návštěvě se automaticky nastaví dlouhodobý cookie s příznakem `HttpOnly`, po uplynutí intervalu pro obnovu se automaticky obnovuje a zároveň podporuje líné načítání ID relace uživatele podle potřeby.

Pokud chcete na základě veřejného seznamu doménových přípon automaticky extrahovat registrovatelnou doménu eTLD+1 a sdílet cookie napříč subdoménami, použijte spolu s [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Příklady použití

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Nakonfigurujte middleware a v RPC zpracovatelské funkci extrahujte identifikátor zařízení a identitu uživatele:

```moonbit
// Vytvoření middleware s callbackem pro vyhledání identity uživatele
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Návratová hodnota 0UL označuje návštěvníka, nenulová hodnota ID přihlášeného uživatele
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Podle potřeby extrahujte v RPC zpracovatelské funkci (výsledky jsou v rámci stejné dávky automaticky kešované)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Popis rozhraní

### Middleware a strategie domén

- `CookieI()`: Vytvoří výchozí middleware pro cookie zařízení (název `"i"`, pouze pro aktuální doménu, výchozí obnova po 12 dnech)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Vytvoří a připojí asynchronní callback pro rozbor identity uživatele; druhá verze navíc přijímá `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfigurují název cookie, strategii domény, příznak `Secure` a zda důvěřovat `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Nastavují interval obnovy a zdroj času
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Nastaví nebo nahradí asynchronní analyzátor identity uživatele u již existující instance
- `CookieI::wrap(next)`: Implementuje `@srv.Layer`, vkládá identifikátor zařízení a callback pro vyhledání do atributů požadavku a podle potřeby zapisuje `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definují strategii `Domain` typu Host-Only, pevně nastavenou doménu nebo vlastní rozbor

### Extrahování identity a datové typy

- `extract_device(ctx)`: Extrahuje `DeviceId` pro aktuální dávku; pokud není middleware připojen, dočasně vygeneruje nový identifikátor
- `extract_guest_uid(ctx)`: Zavolá nakonfigurovaný callback pro vyhledání `GuestUid` (při nepřihlášení `0`) a sdílí keš v rámci dávky s `extract_uid`
- `extract_uid(ctx)`: Extrahuje `Uid` přihlášeného uživatele; pokud vyhledání vrátí `0`, vyvolá chybu stavu `NeedSignin`
- `DeviceId`: Poskytuje metody `to_bytes()`, `to_base64()` (22znakový klíč pro směrování), `is_new()` a `is_renewed()`
- `Uid` / `GuestUid`: Obalové typy pro identitu uživatele, které pomocí `val()` poskytují identifikátor `UInt64`
- `CookieError`: Chyby konfigurace a ověření, včetně `BadDomain`, `BadName` a metody `message()`

### Pomocné funkce pro kódování a konstanty

- `b64url_encode(data)` / `b64url_decode(str)`: Kódování a dekódování base64url bez doplňování
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Pomocné funkce pro normalizaci domén a ověřování syntaxe
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Konstanty pro výchozí název cookie, výchozí dobu obnovy v sekundách, počet bajtů identifikátoru zařízení a horní mez platnosti
