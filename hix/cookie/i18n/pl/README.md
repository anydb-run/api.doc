# hix/cookie

Middleware do wystawiania, automatycznego odnawiania i asynchronicznego pobierania tożsamości użytkownika dla plików cookie urządzeń bezstanowych (domyślna nazwa `i`).

Każdy identyfikator urządzenia jest zakodowany jako 26-znakowy ciąg base64url, składający się z 16 bajtów kryptograficznie losowych danych oraz 3 bajtów kodujących liczbę dni od wystawienia. Przy pierwszym dostępie automatycznie wysyłane jest trwałe cookie z flagą `HttpOnly`, a po osiągnięciu interwału odnowienia jest ono automatycznie odnawiane; obsługuje również leniwe pobieranie identyfikatora sesji użytkownika na żądanie.

Aby automatycznie wyodrębniać domenę eTLD+1 na podstawie publicznej listy sufiksów i współdzielić cookie między subdomenami, użyj [hix/cookie/psl](https://github.com/anydb-run/api/tree/main/hix/cookie/psl).

## Przykład użycia

Importuj w pliku `moon.pkg`:

```moonbit
import {
  "anydb/api/hix/cookie",
  "anydb/api/hix/core",
  "anydb/api/http/srv",
}
```

Skonfiguruj middleware i wyodrębnij tożsamość urządzenia oraz użytkownika w funkcji obsługi RPC:

```moonbit
// Utwórz middleware z funkcją zwrotną do wyszukiwania tożsamości użytkownika
let cookie_layer = @cookie.CookieI::uid(async fn(dev, host) {
  ignore((dev, host))
  // Zwrócenie 0UL oznacza gościa; wartość różna od zera oznacza identyfikator zalogowanego użytkownika
  1001UL
})
  .with_domain(@cookie.CookieDomain::fixed("example.com"))
  .with_renew_days(7)

let svc = @srv.Router()
  .route(Put, "/rpc", @core.RpcService(handler))
  .layer(cookie_layer)

// Wyodrębniaj na żądanie w funkcji obsługi RPC (wyniki są automatycznie buforowane w ramach tej samej partii)
let dev = @cookie.extract_device(ctx)
let guest = @cookie.extract_guest_uid(ctx)
let uid = @cookie.extract_uid(ctx)
ignore((dev.to_base64(), guest.val(), uid.val()))
```

## Opis interfejsu

### Middleware i polityki domenowe

- `CookieI()`: Tworzy domyślne middleware dla cookie urządzenia (nazwa `"i"`, tylko bieżąca domena, domyślne odnowienie po 12 dniach)
- `CookieI::uid(lookup)` / `CookieI::uid_head(lookup)`: Tworzy i podłącza asynchroniczną funkcję zwrotną do analizy tożsamości użytkownika; druga wersja dodatkowo przyjmuje `@srv.Request`
- `CookieI::with_name(name)` / `with_domain(domain)` / `with_secure(flag)` / `with_trusted_forwarded_host(flag)`: Konfiguruje nazwę cookie, politykę domeny, atrybut `Secure` oraz opcję zaufania do `X-Forwarded-Host`
- `CookieI::with_renew_sec(sec)` / `with_renew_days(days)` / `with_clock(fn)`: Ustawia interwał odnowienia oraz źródło czasu
- `CookieI::with_uid_lookup(lookup)` / `with_uid_head(lookup)`: Ustawia lub zastępuje asynchroniczny parser tożsamości użytkownika w istniejącej instancji
- `CookieI::wrap(next)`: Implementuje `@srv.Layer`, wstrzykując identyfikator urządzenia i funkcję zwrotną do wyszukiwania do atrybutów żądania oraz zapisując `Set-Cookie` w razie potrzeby
- `CookieDomain::host_only()` / `CookieDomain::fixed(domain)` / `CookieDomain::custom(fn)`: Definiuje polityki `Domain` typu Host-Only, stałej domeny lub niestandardowej analizy

### Wyodrębnianie tożsamości i typy danych

- `extract_device(ctx)`: Wyodrębnia `DeviceId` z bieżącej partii; jeśli middleware nie jest podłączone, tymczasowo generuje nowy identyfikator
- `extract_guest_uid(ctx)`: Wywołuje skonfigurowaną funkcję zwrotną do wyszukiwania, aby pobrać `GuestUid` (wartość `0` dla niezalogowanych), i współdzieli bufor w ramach partii z `extract_uid`
- `extract_uid(ctx)`: Wyodrębnia `Uid` zalogowanego użytkownika; jeśli wyszukiwanie zwróci `0`, rzuca błąd stanu `NeedSignin`
- `DeviceId`: Udostępnia metody `to_bytes()`, `to_base64()` (22-znakowy klucz routingu), `is_new()` oraz `is_renewed()`
- `Uid` / `GuestUid`: Typy opakowujące tożsamość użytkownika; identyfikator `UInt64` uzyskuje się za pomocą `val()`
- `CookieError`: Błędy walidacji konfiguracji, w tym `BadDomain`, `BadName` oraz `message()`

### Pomocnicze funkcje kodowania i stałe

- `b64url_encode(data)` / `b64url_decode(str)`: Kodowanie i dekodowanie base64url bez dopełnienia
- `ascii_to_lower(str)` / `is_valid_cookie_domain(str)` / `parse_authority_host(str)`: Funkcje pomocnicze do normalizacji i walidacji składni domen
- `DEFAULT_COOKIE_NAME` / `DEFAULT_RENEW_SEC` / `DEVICE_ID_LEN` / `MAX_AGE_SEC`: Stałe określające domyślną nazwę cookie, domyślny czas odnowienia w sekundach, liczbę bajtów identyfikatora urządzenia oraz maksymalny okres ważności
