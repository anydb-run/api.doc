# hix/cookie

Bezstavový middleware pre vydávanie, automatické obnovenie a asynchrónne extrahovanie identifikácie používateľa – Cookie zariadenia (výchozie meno `i`).

Každý identifikátor zariadenia je kódovaný ako 26-znakový base64url reťazec zložený z 16 bajtov kryptografickej náhody a 3 bajtov dĺžky platnosti; pri prvej návšteve sa automaticky vyhodnotí `HttpOnly` Cookie s dlhou expiráciou, po dosiahnutí intervalu obnovenia sa vykoná posuvné obnovenie, súčasne je podporované lenivé načítanie ID používateľskej relácie podľa potreby.

Ak je potrebné na základe zoznamu verejných suffixov (PSL) automaticky extrahovať registrabilnú doménu eTLD+1 a zdieľať Cookie cez poddomény, použite doplnok [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Príklad použitia

Importujte do `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Konfigurujte middleware a extrahujte identifikátor zariadenia a identifikáciu používateľa v RPC spracovávajúcej funkcii:

```moonbit
// Vytvorte middleware s kallbackom na podoznávanie identifikácie používateľa
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Vrátenie 0UL znamená hosť, nenulová hodnota znamená ID prihláseného používateľa
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// V RPC spracovávajúcej funkcii extrahujte podľa potreby (výsledky v rámci rovnakej dávky sa automaticky cachujú)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Rozhranie

### Middleware a politika domény

- `CookieI()`: vytvorí výchozí middleware pre Cookie zariadenia (meno `"i"`, iba aktuálna doména, výchozí interval obnovenia 12 dní)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: vytvorí a pripojí asynchrónny kallback na podoznávanie identifikácie používateľa; druhý variant navyše prijíma `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: konfigurácia mena Cookie, politiky domény, atribútu `Secure` a či dôverovať hlavičke `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: nastavenie intervalu obnovenia a zdroja systémových hodín
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: pre existujúcu inštanciu nastavenie alebo výmena asynchrónneho podoznávateľa identifikácie používateľa
- `CookieI::wrap(next)`: implementuje `@srv.Layer`, injektuje identifikátor zariadenia a kallback do vlastností žiadania a podľa potreby zapisuje hlavičku `Set-Cookie`
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: definícia politiky `Domain` – len hostiteľ, pevná doména alebo vlastné podoznanie

### Extrahovanie identifikácie a dátové typy

- `extract_device(ctx)`: extrahuje `DeviceId` pre aktuálnu dávku; ak middleware nieje pripojený, dočasne vytvorí nový identifikátor
- `extract_guest_uid(ctx)`: volá konfigurovaný kallback na extrahovanie `GuestUid` (neprihlásený = `0`) a zdieľa cache s `extract_uid` v rámci dávky
- `extract_uid(ctx)`: extrahuje `Uid` prihláseného používateľa; ak podoznanie vráti `0`, vyhodnú sa chyba so stavom `NeedSignin`
- `DeviceId`: poskytuje `to_bytes()`, `to_base64()` (22-znakový routingový kľúč), `is_new()` a `is_renewed()`
- `Uid` / `GuestUid`: zabalené typy identifikácie používateľa, cez `val()` sa získa identifikátor typu `UInt64`
- `CookieError`: chyba overovania konfigurácie, zahŕňa `BadDomain`, `BadName` a `message()`

### Kódovanie a pomocné konštanty

- `b64url_encode(data)` / `b64url_decode(str)`: kódovanie a dekódovanie base64url bez dopĺňania (bez paddingu)
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: pomocné funkcie pre normalizáciu a syntaktickú kontrolu domény
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: výchozie meno Cookie, výchozí interval obnovenia v sekundách, počet bajtov identifikátora zariadenia a horná hranica platnosti
