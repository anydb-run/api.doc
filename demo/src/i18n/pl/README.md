# demo/app

Pakiet do konfiguracji głównych tras w przykładowej aplikacji full-stack działającej w środowisku Native i Cloudflare Workers.

Integruje usługi RPC `/todo` i `/probe` wygenerowane przez generator kodu, punkt końcowy sprawdzania stanu `/health`, weryfikację CAPTCHA przez kliknięcie, pliki cookie urządzenia, ograniczanie przepustowości treści żądań, obsługę CORS, wyznaczanie rzeczywistego adresu IP oraz middleware logowania śladów wykonania.

Definicje przykładowych interfejsów znajdują się w [demo/app/api/todo](https://github.com/anydb-run/api/tree/main/demo/app/api/todo) oraz [demo/app/api/probe](https://github.com/anydb-run/api/tree/main/demo/app/api/probe), a wygenerowany kod w [demo/app/gen](https://github.com/anydb-run/api/tree/main/demo/app/gen).

## Przykład użycia

Zaimportuj w pliku `moon.pkg`:

```moonbit
import {
  "anydb/api/demo/app",
  "anydb/api/hix/cookie",
}
```

Zbuduj usługę trasowania i zamontuj ją w nadrzędnym serwerze HTTP:

```moonbit
// Zbuduj instancję usługi, używając domyślnego pamięciowego magazynu CAPTCHA
let svc = @app.build_router(
  cookie_domain=@cookie.CookieDomain::host_only(),
)

// Lub jawnie przekaż niestandardowy magazyn CAPTCHA (np. @captcha_vk.VkCaptchaStore)
let custom_svc = @app.build_router_with_store(
  store,
  captcha_salt=salt_bytes,
)
ignore((svc, custom_svc))
```

Uruchom kompleksowe testy integracyjne, aby zweryfikować sprawdzanie stanu, CAPTCHA, masowe wywołania RPC, strumieniowe komunikaty oraz interfejs diagnostyczny:

```bash
moon test demo/app
```

## Opis interfejsów

- `DEFAULT_BODY_LIMIT`: domyślny limit rozmiaru treści żądania w bajtach, ustalony na 1 MiB
- `build_router(captcha_salt?, cookie_domain?, rpc_cfg?, cap_store?)`: buduje pełną usługę `@srv.Service` z pamięciowym magazynem CAPTCHA; jeśli nie podano soli o prawidłowej długości, generowana jest losowa wartość
- `build_router_with_store(cap_store, captcha_salt?, cookie_domain?, rpc_cfg?)`: buduje usługę trasowania z dowolnym backendem magazynu implementującym `@captcha.Store`, montując po kolei sprawdzanie stanu, wygenerowane trasy RPC oraz `CaptchaLayer`, `CookieI`, `BodyLimit`, `Cors`, `RealIp`, `TraceLog`
- `reset_demo_state()`: resetuje stan pamięciowego magazynu zadań do wykonania w przykładowej aplikacji (służy do izolacji testów)
