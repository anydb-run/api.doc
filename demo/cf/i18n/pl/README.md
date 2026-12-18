# demo/cf

Przykład backendu oparty na [hix/core](https://github.com/anydb-run/api/tree/main/hix/core), uruchamiający binarne interfejsy RPC i kodów weryfikacyjnych w Cloudflare Workers Wasm-GC oraz wykrywający węzły PostgreSQL i Valkey przez `cloudflare:sockets` (bez hostowania plików statycznych).

Dynamiczne żądania przechodzą przez mostek wywołań zwrotnych (nie-JSPI) do współprogramów MoonBit, wdrażając routing biznesowy spójny z wejściem natywnym oraz przełączanie awaryjne między wieloma węzłami.

Do integracji frontendu (np. `Captcha.hix`) uruchom `bun dev` w `~/rs/any/webc`, w połączeniu z `bun demo/cf/dev.js` (domyślnie nasłuchuje port `18762`).

## Architektura i ponowne wykorzystanie

- Biblioteka adaptacji sond wielocelowych [demo/db](https://github.com/anydb-run/api/tree/main/demo/db): enkapsuluje analizę `PG_URL` i `VK_URL` oraz logikę wykrywania wielu węzłów, udostępniając ją do wspólnego wywoływania w tym przykładzie i w [demo/native](https://github.com/anydb-run/api/tree/main/demo/native)
- Klej punktów wejścia [demo/cf/app.mbt](https://github.com/anydb-run/api/tree/main/demo/cf/app.mbt): podczas inicjalizacji modułu rejestruje `@cf_sock.init_cf_sockets()`, `@demo_db.register()` oraz fabrykę routingu, a także eksportuje do hosta `cf_on` i `http_start`
- Wejście mostka gniazd [cf/worker/socket_bridge.js](https://github.com/anydb-run/api/tree/main/cf/worker/socket_bridge.js): do czystego mostka HTTP dołączony moduł `cloudflare:sockets`; [demo/cf/worker/index.js](https://github.com/anydb-run/api/tree/main/demo/cf/worker/index.js) bezpośrednio przekierowuje żądania do warstwy mostka
- Skrypty wspólne i narzędzia testowe: [demo/cf/lib/rpc.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/rpc.js) odpowiada za kodowanie i dekodowanie ramek binarnych oraz analizę identyfikatorów funkcji, [demo/cf/lib/stage.js](https://github.com/anydb-run/api/tree/main/demo/cf/lib/stage.js) składa katalog uruchomieniowy `workerd`, a [tool/lib/mockDb.js](https://github.com/anydb-run/api/tree/main/tool/lib/mockDb.js) zapewnia lokalną usługę symulacyjną.

## Optymalizacja wydajności i rozmiaru

- Inlining instrukcji SIMD128: [buf/moon.pkg](https://github.com/anydb-run/api/tree/main/buf/moon.pkg) w celach `wasm` i `wasm-gc` włącza [buf/internal/wasm](https://github.com/anydb-run/api/tree/main/buf/internal/wasm), wykorzystując instrukcje wektorowe `@simd` do przyspieszenia wyszukiwania bajtów w buforze.
- Ujednolicony preset optymalizacji: [tool/lib/wasmOpt.js](https://github.com/anydb-run/api/tree/main/tool/lib/wasmOpt.js) i [tool/lib/build.js](https://github.com/anydb-run/api/tree/main/tool/lib/build.js) utrzymują zestaw funkcji obsługiwanych przez Cloudflare Workers, domyślnie włączane przez [wasm.gc.release.js](https://github.com/anydb-run/api/tree/main/wasm.gc.release.js) i [wasm.gc.debug.js](https://github.com/anydb-run/api/tree/main/wasm.gc.debug.js).
- Kompromis między minimalizacją a debugowaniem: kompilacja Release włącza `--closed-world`, `--type-finalizing`, `--type-merging`, `--optimize-casts`, `--gufa-optimizing`, `-Oz` oraz `--strip-*` w celu usunięcia sekcji debugowania; kompilacja Debug używa `-O1 -g`, aby zachować symbole debugowania; skrypty obsługują nadpisywanie poziomu optymalizacji za pomocą `--opt`.
- Optymalizacja ciągów znaków na etapie łączenia: [demo/cf/moon.pkg](https://github.com/anydb-run/api/tree/main/demo/cf/moon.pkg) włącza `use-js-builtin-string` i `imported-string-constants`, co w połączeniu z `wasm_esm_integration_builtins` zmniejsza rozmiar mostka dla ciągów znaków.

## Informacje o konfiguracji

- Nazwa docelowego Workera: eksportuj `CF_NAME` w lokalnym pliku `demo/cf/conf/cf/CF.js` lub nadpisz ją za pomocą zmiennej środowiskowej `CF_WORKER_NAME`; w przypadku braku konfiguracji nastąpi powrót do wartości z [demo/cf/conf.example/cf/CF.js](https://github.com/anydb-run/api/tree/main/demo/cf/conf.example/cf/CF.js).
- Dane uwierzytelniające interfejsu: eksportuj `CF_TOKEN` i `CF_ID` w pliku `~/.config/token/cf.js`.
- Wykrywanie bazy danych i pamięci podręcznej: w pliku `demo/cf/conf/cf/env.js` lub w zmiennych środowiskowych ustaw `PG_URL`, `VK_URL`; wiele równorzędnych węzłów oddziel angielskimi przecinkami — [tool/lib/cf/conf.js](https://github.com/anydb-run/api/tree/main/tool/lib/cf/conf.js) rozpozna je jako `secret_text` i prześle w celu powiązania

```sh
# Przykład ciągu połączeń dla wielu węzłów
PG_URL='postgres://user:pass@pg1:5432/db?sslmode=require&sslnegotiation=direct,postgres://user:pass@pg2:5432/db?sslmode=require&sslnegotiation=direct'
VK_URL='valkeys://:pass@vk1:6379/0,valkeys://:pass@vk2:6379/0'
```

## Uruchamianie i wdrażanie

```sh
# Uruchomienie testów end-to-end obejmujących demo/native i demo/cf (weryfikacja SIMD128, RPC, kodów weryfikacyjnych i przełączania awaryjnego)
bun test ./demo/test.js

# Uruchomienie lokalnego serwera deweloperskiego workerd (domyślnie nasłuchuje http://127.0.0.1:18762)
bun demo/cf/dev.js

# Kompilacja produktów na poziomie optymalizacji Debug oraz Release
./wasm.gc.debug.js demo/cf
./wasm.gc.release.js demo/cf

# Pakowanie i optymalizacja, wdrożenie w Cloudflare Workers oraz uruchomienie weryfikacji w środowisku produkcyjnym
bun demo/cf/dist.js
```
