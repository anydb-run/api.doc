# log

Wieloplatformowa biblioteka do strukturalnego logowania (obsługuje `native`, `wasm`, `wasm-gc` i `js`), zero wewnętrznych zależności od pakietów; czas wykonania ujednolicony w milisekundach z jednym miejscem po przecinku (np. `ms=0.3`), obsługuje filtrowanie według zakresu modułu, automatyczne podnoszenie poziomu alertów dla powolnych żądań/zapytań oraz płynną integrację z HTTP, `hix` RPC, PostgreSQL i Valkey.

## Główne funkcje

- **Bezpieczne wyjście wieloplatformowe**: `native`/`js` domyślnie zapisują do standardowego wyjścia, a `wasm`/`wasm-gc` domyślnie mają pustą implementację (aby uniknąć importowania `spectest`); w Cloudflare Workers [hio/cf](https://github.com/anydb-run/api/tree/main/hio/cf) automatycznie montuje hostowane metody `console.debug`/`log`/`warn`/`error`.
- **Ujednolicony format czasu (ms, z jednym miejscem po przecinku)**: za pomocą `@exec.now_us()` i `@log.us_to_ms(...)` zbierany jest monotoniczny czas na poziomie mikrosekund, a następnie `@log.ms` i `format_ms` ujednolicają go do wartości w milisekundach z jednym miejscem po przecinku (np. `ms=0.3`, `ms=12.0`).
- **Obsługa dwóch formatów**: obsługuje czytelny dla człowieka format `Text` (`INFO  [http] method=GET path=/health status=200 ok=true ms=0.4`) oraz jednoliniowy format `Json` (`{"ts":...,"level":"info","scope":"http",...,"ms":0.4}`).
- **Poziom zakresu i próg powolności**: obsługuje globalny `Level` (`Debug` / `Info` / `Warn` / `Error` / `Off`), kontrolę zakresu za pomocą `set_scope_level` oraz konfigurację przez `set_slow_ms` lub zmienne środowiskowe (`LOG_LEVEL`, `LOG_FORMAT`, `LOG_MAX_LEN`, `LOG_SLOW_MS`, `LOG_HTTP_SLOW_MS`, `LOG_RPC_SLOW_MS`, `LOG_PG_SLOW_MS`, `LOG_VK_SLOW_MS`).
- **Automatyczne wstawianie znaczników w całym łańcuchu**:
  - **HTTP**: `@mw.TraceLog::with_log()` automatycznie rejestruje metodę żądania `[http]` (`GET`/`PUT`/`POST` itp.), ścieżkę, ciąg zapytań, kod statusu, `ok`, adres IP klienta oraz czas `ms`.
  - **`hix` RPC**: `@core.RpcConfig::default().with_log()` w połączeniu z `hix/gen` automatycznie rejestruje nazwę funkcji `[rpc]`, identyfikator wywołania, zdekodowane parametry żądania (`#derive(Debug)`), status i kod odpowiedzi, błędy biznesowe, `ok` oraz czas `ms`.
  - **PostgreSQL**: `@pg` automatycznie rejestruje węzeł `[pg]`, nazwę bazy danych, zapytanie SQL, listę parametrów, `ok`, błędy oraz czas `ms`.
  - **Valkey**: `@vk` automatycznie rejestruje węzeł `[vk]`, podsumowanie polecenia lub potoku, parametry (hasła z `AUTH` i `HELLO ... AUTH` są automatycznie maskowane jako `"***"`), `ok`, błędy oraz czas `ms`.

## Szybki start

```moonbit
// Inicjalizacja kodu (domyślny poziom to Off, aby nie wpływać na testy i benchmarki)
@log.setup(level=Info, format=Text)
@log.set_slow_ms("pg", 50.0)

// lub inicjalizacja ze zmiennych środowiskowych (np. LOG_LEVEL=info LOG_FORMAT=json)
@log.init_from_env(key => @env.get_env_var(key))
@log.set_clock(@exec.now_ms)
```
